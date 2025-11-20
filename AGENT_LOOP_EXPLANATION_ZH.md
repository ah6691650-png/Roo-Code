# Roo Code Agent Loop 主循环深度解析

## 一、概览：从提示词到执行的完整链路

Roo Code 的 Agent Loop 是一个精心设计的"思考-决策-行动-反馈"循环。简单来说，它就像一个永不停歇的对话机器：

1. 给 AI 一个任务描述和工具清单（系统提示词）
2. AI 思考后决定调用哪个工具
3. 执行工具并收集结果
4. 把结果反馈给 AI
5. 重复直到任务完成

核心代码位于 `/src/core/task/Task.ts`，整个循环由 `initiateTaskLoop()` 启动，通过 `recursivelyMakeClineRequests()` 递归处理每一轮对话。

---

## 二、系统提示词：Agent 的"操作手册"

### 2.1 提示词的动态组装

系统提示词不是写死的文本，而是根据当前上下文动态生成的。核心函数是 `SYSTEM_PROMPT`（位于 `/src/core/prompts/system.ts`）：

```typescript
export const SYSTEM_PROMPT = async (
  context: vscode.ExtensionContext,
  cwd: string,
  supportsComputerUse: boolean,
  mcpHub?: McpHub,
  diffStrategy?: DiffStrategy,
  // ... 更多参数
): Promise<string> => {
  // 1. 尝试加载用户自定义提示词文件
  const fileCustomSystemPrompt = await loadSystemPromptFile(cwd, mode, variablesForPrompt)

  if (fileCustomSystemPrompt) {
    return `${roleDefinition}\n${fileCustomSystemPrompt}\n${customInstructions}`
  }

  // 2. 动态生成标准提示词
  return generatePrompt(context, cwd, supportsComputerUse, ...)
}
```

### 2.2 提示词的模块化结构

标准提示词由多个独立的 section 组装而成（`/src/core/prompts/sections/`）：

```typescript
const basePrompt = `${roleDefinition}

${markdownFormattingSection()}

${getSharedToolUseSection(effectiveProtocol)}${toolsCatalog}

${getToolUseGuidelinesSection(codeIndexManager, effectiveProtocol)}

${mcpServersSection}

${getCapabilitiesSection(cwd, supportsComputerUse, mode, ...)}

${modesSection}

${getRulesSection(cwd, supportsComputerUse, mode, ...)}

${getSystemInfoSection(cwd)}

${getObjectiveSection(codeIndexManager, experiments)}

${await addCustomInstructions(baseInstructions, globalCustomInstructions, ...)}`
```

**关键点**：

- **角色定义**（roleDefinition）：告诉 AI "你是谁"（如 Code 模式、Architect 模式）
- **工具目录**（toolsCatalog）：仅在 XML 协议下包含，列出所有可用工具的详细说明
- **能力描述**（getCapabilitiesSection）：描述 AI 能做什么，包含工作流示例
- **规则约束**（getRulesSection）：严格的执行规则，如"使用 write_to_file 必须提供完整文件内容"
- **系统信息**（getSystemInfoSection）：当前工作目录、操作系统等环境细节

### 2.3 上下文注入的时机

提示词在每次 API 请求前通过 `getSystemPrompt()` 重新生成（Task.ts 第 2816 行）：

```typescript
private async getSystemPrompt(): Promise<string> {
  // 等待 MCP hub 初始化
  if (mcpEnabled) {
    mcpHub = await McpServerManager.getInstance(provider.context, provider)
    await pWaitFor(() => !mcpHub!.isConnecting, { timeout: 10_000 })
  }

  // 获取 .rooignore 指令
  const rooIgnoreInstructions = this.rooIgnoreController?.getInstructions()

  // 动态生成提示词
  return await SYSTEM_PROMPT(
    this.providerRef.deref()!.context,
    this.cwd,
    this.api.getModel().info.supportsComputerUse,
    mcpHub,
    this.diffStrategy,
    // ...
  )
}
```

**上下文注入策略**：

- **静态上下文**：系统信息、工具定义 → 在系统提示词中
- **动态上下文**：文件结构、诊断信息、环境变量 → 在用户消息的 `environment_details` 中
- **实时上下文**：工具执行结果、用户反馈 → 在用户消息的 `tool_result` 块中

---

## 三、主循环架构：栈式递归的巧妙设计

### 3.1 双层循环结构

```typescript
async initiateTaskLoop(userContent: Anthropic.Messages.ContentBlockParam[]): Promise<void> {
  let nextUserContent = userContent
  let includeFileDetails = true

  this.emit(RooCodeEventName.TaskStarted)

  while (!this.abort) {
    // 核心递归函数
    const didEndLoop = await this.recursivelyMakeClineRequests(nextUserContent, includeFileDetails)
    includeFileDetails = false // 只在第一次包含文件详情

    if (didEndLoop) {
      break
    } else {
      // AI 没有使用工具，提醒它必须调用工具
      nextUserContent = [{ type: "text", text: formatResponse.noToolsUsed(toolProtocol) }]
      this.consecutiveMistakeCount++
    }
  }
}
```

**外层循环**：处理"AI 没调用任何工具"的情况  
**内层循环**：`recursivelyMakeClineRequests()` 使用栈实现伪递归，处理每一轮 LLM 请求

### 3.2 栈式请求管理

```typescript
async recursivelyMakeClineRequests(
  userContent: Anthropic.Messages.ContentBlockParam[],
  includeFileDetails: boolean = false,
): Promise<boolean> {
  interface StackItem {
    userContent: Anthropic.Messages.ContentBlockParam[]
    includeFileDetails: boolean
    retryAttempt?: number
    userMessageWasRemoved?: boolean
  }

  const stack: StackItem[] = [{ userContent, includeFileDetails, retryAttempt: 0 }]

  while (stack.length > 0) {
    const currentItem = stack.pop()!
    const currentUserContent = currentItem.userContent

    // 1. 处理暂停（等待子任务）
    if (this.isPaused) {
      await this.waitForSubtask()
    }

    // 2. 处理连续错误限制
    if (this.consecutiveMistakeCount >= this.consecutiveMistakeLimit) {
      // 询问用户指导...
    }

    // 3. 解析用户内容中的 @mentions
    const parsedUserContent = await processUserContentMentions({ ... })

    // 4. 添加环境详情
    const environmentDetails = await getEnvironmentDetails(this, currentIncludeFileDetails)
    const finalUserContent = [...parsedUserContent, { type: "text", text: environmentDetails }]

    // 5. 添加到对话历史
    await this.addToApiConversationHistory({ role: "user", content: finalUserContent })

    // 6. 调用 API 并处理流式响应（见下一节）
    const stream = this.attemptApiRequest()
    // ... 处理 stream ...

    // 7. 如果有工具结果，推回栈中继续
    if (this.userMessageContent.length > 0) {
      stack.push({
        userContent: [...this.userMessageContent],
        includeFileDetails: false,
      })
      await new Promise(resolve => setImmediate(resolve)) // 让出控制权
    }
  }

  return false
}
```

**为什么使用栈而不是递归**？  
避免 JavaScript 调用栈溢出，同时支持：

- 错误重试（重新推入栈）
- 任务暂停/恢复（子任务机制）
- 更好的内存管理

---

## 四、流式处理：三种协议的统一解析

### 4.1 协议选择机制

Roo Code 支持两种工具调用协议：

- **XML 协议**：工具调用嵌入在文本中，如 `<write_to_file><path>test.js</path>...</write_to_file>`
- **Native 协议**：使用 LLM 原生的 tool_call 格式（如 Anthropic、OpenAI 的标准格式）

协议由 `resolveToolProtocol()` 根据模型能力自动选择：

```typescript
const streamProtocol = resolveToolProtocol(this.apiConfiguration, this.api.getModel().info)
const shouldUseXmlParser = streamProtocol === "xml"
```

### 4.2 流式 chunk 的分类处理

```typescript
const stream = this.attemptApiRequest()
this.isStreaming = true

try {
	const iterator = stream[Symbol.asyncIterator]()
	let item = await iterator.next()

	while (!item.done) {
		const chunk = item.value
		item = await iterator.next()

		switch (chunk.type) {
			case "reasoning": {
				// 思考过程（如 o1 模型的 reasoning）
				reasoningMessage += chunk.text
				await this.say("reasoning", formattedReasoning, undefined, true)
				break
			}

			case "usage": {
				// token 使用统计
				inputTokens += chunk.inputTokens
				outputTokens += chunk.outputTokens
				cacheWriteTokens += chunk.cacheWriteTokens ?? 0
				cacheReadTokens += chunk.cacheReadTokens ?? 0
				break
			}

			case "grounding": {
				// Gemini 的 grounding sources
				if (chunk.sources?.length > 0) {
					pendingGroundingSources.push(...chunk.sources)
				}
				break
			}

			case "tool_call": {
				// Native 协议的工具调用
				const toolUse = NativeToolCallParser.parseToolCall({
					id: chunk.id,
					name: chunk.name as ToolName,
					arguments: chunk.arguments,
				})
				toolUse.id = chunk.id // 保存 ID 用于后续 tool_result
				this.assistantMessageContent.push(toolUse)
				presentAssistantMessage(this)
				break
			}

			case "text": {
				// 文本内容
				assistantMessage += chunk.text

				if (shouldUseXmlParser && this.assistantMessageParser) {
					// XML 协议：解析 XML 标签
					this.assistantMessageContent = this.assistantMessageParser.processChunk(chunk.text)
				} else {
					// Native 协议：纯文本
					const lastBlock = this.assistantMessageContent[this.assistantMessageContent.length - 1]
					if (lastBlock?.type === "text" && lastBlock.partial) {
						lastBlock.content = assistantMessage
					} else {
						this.assistantMessageContent.push({
							type: "text",
							content: assistantMessage,
							partial: true,
						})
					}
				}

				presentAssistantMessage(this)
				break
			}
		}

		// 检查中断条件
		if (this.abort || this.didRejectTool || this.didAlreadyUseTool) {
			break
		}
	}
} finally {
	this.isStreaming = false
}
```

### 4.3 XML 解析器的增量式设计

XML 协议下，`AssistantMessageParser` 负责从流式文本中提取工具调用：

```typescript
// AssistantMessageParser.ts 的核心逻辑
class AssistantMessageParser {
	private buffer: string = ""
	private contentBlocks: AssistantMessageContent[] = []

	processChunk(text: string): AssistantMessageContent[] {
		this.buffer += text

		// 提取完整的 XML 标签
		const toolTagRegex = /<(write_to_file|apply_diff|...)>/g
		let match

		while ((match = toolTagRegex.exec(this.buffer)) !== null) {
			const toolName = match[1]
			const startIdx = match.index

			// 查找配对的闭合标签
			const closeTag = `</${toolName}>`
			const endIdx = this.buffer.indexOf(closeTag, startIdx)

			if (endIdx !== -1) {
				// 提取完整工具调用
				const toolXml = this.buffer.slice(startIdx, endIdx + closeTag.length)
				const toolUse = this.parseToolXml(toolName, toolXml)
				this.contentBlocks.push(toolUse)

				// 从 buffer 中移除已处理内容
				this.buffer = this.buffer.slice(endIdx + closeTag.length)
			}
		}

		return this.contentBlocks
	}

	parseToolXml(toolName: string, xml: string): ToolUse {
		// 解析参数标签
		const params = {}
		const paramRegex = /<(\w+)>(.*?)<\/\1>/gs
		let paramMatch

		while ((paramMatch = paramRegex.exec(xml)) !== null) {
			params[paramMatch[1]] = paramMatch[2]
		}

		return {
			type: "tool_use",
			name: toolName,
			params: params,
			partial: false,
		}
	}
}
```

---

## 五、工具执行：审批、运行、反馈

### 5.1 `presentAssistantMessage()` 的职责

这是整个系统中最复杂的函数（823 行），负责：

1. 逐个遍历 `assistantMessageContent` 数组
2. 显示文本内容
3. 请求用户批准工具调用
4. 执行工具
5. 收集结果到 `userMessageContent`

```typescript
export async function presentAssistantMessage(cline: Task) {
	// 使用锁防止并发执行
	if (cline.presentAssistantMessageLocked) {
		cline.presentAssistantMessageHasPendingUpdates = true
		return
	}
	cline.presentAssistantMessageLocked = true

	// 获取当前要处理的内容块
	if (cline.currentStreamingContentIndex >= cline.assistantMessageContent.length) {
		if (cline.didCompleteReadingStream) {
			cline.userMessageContentReady = true // 信号：可以发送下一轮请求
		}
		cline.presentAssistantMessageLocked = false
		return
	}

	const block = cloneDeep(cline.assistantMessageContent[cline.currentStreamingContentIndex])

	switch (block.type) {
		case "text": {
			// 显示文本（移除 <thinking> 标签等）
			await cline.say("text", cleanedContent)
			break
		}

		case "tool_use": {
			// 工具调用处理（见下一节）
			break
		}
	}

	// 递归调用自己处理下一个 block
	cline.currentStreamingContentIndex++
	cline.presentAssistantMessageLocked = false

	if (cline.presentAssistantMessageHasPendingUpdates) {
		await presentAssistantMessage(cline)
	}
}
```

### 5.2 工具执行的标准流程

```typescript
case "tool_use": {
  // 1. 确定协议
  const toolCallId = (block as any).id
  const toolProtocol = toolCallId ? TOOL_PROTOCOL.NATIVE : TOOL_PROTOCOL.XML

  // 2. 定义结果推送函数
  const pushToolResult = (content: ToolResponse) => {
    if (toolProtocol === TOOL_PROTOCOL.NATIVE) {
      // Native: 使用 tool_result 块
      cline.userMessageContent.push({
        type: "tool_result",
        tool_use_id: toolCallId,
        content: typeof content === "string" ? content : extractText(content),
      })
    } else {
      // XML: 使用文本描述
      cline.userMessageContent.push({ type: "text", text: `[${block.name}] Result:` })
      cline.userMessageContent.push({ type: "text", text: content })
    }
    cline.didAlreadyUseTool = true // 防止一轮多次工具调用
  }

  // 3. 请求用户批准
  const askApproval = async (type: ClineAsk, message?: string) => {
    const { response, text, images } = await cline.ask(type, message)

    if (response !== "yesButtonClicked") {
      // 用户拒绝
      if (text) {
        await cline.say("user_feedback", text, images)
        pushToolResult(formatResponse.toolDeniedWithFeedback(text, toolProtocol))
      } else {
        pushToolResult(formatResponse.toolDenied(toolProtocol))
      }
      cline.didRejectTool = true
      return false
    }

    // 用户批准（带反馈）
    if (text) {
      await cline.say("user_feedback", text, images)
      pushToolResult(formatResponse.toolApprovedWithFeedback(text, toolProtocol))
    }
    return true
  }

  // 4. 验证工具使用
  validateToolUse(
    block.name as ToolName,
    mode ?? defaultModeSlug,
    customModes ?? [],
    { apply_diff: cline.diffEnabled },
    block.params,
  )

  // 5. 检查重复工具调用
  const repetitionCheck = cline.toolRepetitionDetector.check(block)
  if (!repetitionCheck.allowExecution) {
    // 提示用户工具重复调用...
    break
  }

  // 6. 分发到具体工具处理器
  switch (block.name) {
    case "write_to_file":
      await checkpointSaveAndMark(cline) // 创建检查点
      await writeToFileTool.handle(cline, block, {
        askApproval,
        handleError,
        pushToolResult,
        removeClosingTag,
        toolProtocol,
      })
      break

    case "apply_diff":
      await checkpointSaveAndMark(cline)
      await applyDiffTool.handle(cline, block, { ... })
      break

    case "read_file":
      await readFileTool.handle(cline, block, { ... })
      break

    case "execute_command":
      await executeCommandTool.handle(cline, block, { ... })
      break

    case "attempt_completion":
      await attemptCompletionTool.handle(cline, block, { ... })
      break

    // ... 其他工具
  }

  break
}
```

### 5.3 工具处理器的标准结构

以 `ReadFileTool` 为例：

```typescript
export const readFileTool = {
	async handle(cline: Task, toolUse: ToolUse<"read_file">, callbacks: ToolCallbacks) {
		const { path } = toolUse.params
		const { askApproval, pushToolResult, handleError, toolProtocol } = callbacks

		try {
			// 1. 显示工具调用信息
			await cline.say("tool", JSON.stringify({ tool: "read_file", path }))

			// 2. 请求批准（如果需要）
			const approved = await askApproval("tool", JSON.stringify({ tool: "read_file", path }))
			if (!approved) return

			// 3. 执行操作
			const absolutePath = path.isAbsolute(path) ? path : join(cline.cwd, path)
			const content = await fs.readFile(absolutePath, "utf-8")

			// 4. 返回结果
			pushToolResult(`File content (${content.split("\n").length} lines):\n\n${content}`)
		} catch (error) {
			await handleError("reading file", error)
		}
	},
}
```

---

## 六、响应格式化：协议感知的输出

### 6.1 根据协议格式化响应

`formatResponse` 对象（`/src/core/prompts/responses.ts`）提供了协议感知的格式化函数：

```typescript
export const formatResponse = {
	toolDenied: (protocol?: ToolProtocol) => {
		if (isNativeProtocol(protocol ?? TOOL_PROTOCOL.XML)) {
			return JSON.stringify({
				status: "denied",
				message: "The user denied this operation.",
			})
		}
		return `The user denied this operation.`
	},

	toolDeniedWithFeedback: (feedback?: string, protocol?: ToolProtocol) => {
		if (isNativeProtocol(protocol ?? TOOL_PROTOCOL.XML)) {
			return JSON.stringify({
				status: "denied",
				message: "The user denied this operation and provided the following feedback",
				feedback: feedback,
			})
		}
		return `The user denied this operation and provided the following feedback:\n<feedback>\n${feedback}\n</feedback>`
	},

	toolError: (error?: string, protocol?: ToolProtocol) => {
		if (isNativeProtocol(protocol ?? TOOL_PROTOCOL.XML)) {
			return JSON.stringify({
				status: "error",
				message: "The tool execution failed",
				error: error,
			})
		}
		return `The tool execution failed with the following error:\n<error>\n${error}\n</error>`
	},

	noToolsUsed: (protocol?: ToolProtocol) => {
		const instructions = getToolInstructionsReminder(protocol)

		return `[ERROR] You did not use a tool in your previous response! Please retry with a tool use.

${instructions}

# Next Steps

If you have completed the user's task, use the attempt_completion tool.
If you require additional information from the user, use the ask_followup_question tool.
Otherwise, proceed with the next step of the task.`
	},

	// ... 更多格式化函数
}
```

**关键差异**：

- **Native 协议**：JSON 格式，结构化清晰，易于解析
- **XML 协议**：自然语言 + XML 标签，更符合早期 LLM 的训练数据

### 6.2 工具结果的包装

```typescript
const pushToolResult = (content: ToolResponse) => {
	if (toolProtocol === TOOL_PROTOCOL.NATIVE) {
		// Native: 分离文本和图片
		let resultContent: string
		let imageBlocks: Anthropic.ImageBlockParam[] = []

		if (typeof content === "string") {
			resultContent = content || "(tool did not return anything)"
		} else {
			const textBlocks = content.filter((item) => item.type === "text")
			imageBlocks = content.filter((item) => item.type === "image")
			resultContent = textBlocks.map((item) => item.text).join("\n") || "(tool did not return anything)"
		}

		// 添加 tool_result 块
		cline.userMessageContent.push({
			type: "tool_result",
			tool_use_id: toolCallId,
			content: resultContent,
		})

		// 图片作为独立块
		if (imageBlocks.length > 0) {
			cline.userMessageContent.push(...imageBlocks)
		}
	} else {
		// XML: 文本描述
		cline.userMessageContent.push({ type: "text", text: `[${block.name}] Result:` })
		if (typeof content === "string") {
			cline.userMessageContent.push({ type: "text", text: content || "(tool did not return anything)" })
		} else {
			cline.userMessageContent.push(...content)
		}
	}

	cline.didAlreadyUseTool = true
}
```

---

## 七、上下文管理：三层注入策略

### 7.1 系统层上下文（System Prompt）

在每次请求前生成，包含：

- **角色定义**：当前模式的职责描述
- **工具清单**：所有可用工具及其详细说明（XML 协议）
- **规则约束**：严格的操作规范
- **能力说明**：工作流示例和最佳实践

**示例**（`getCapabilitiesSection()` 的部分输出）：

```
CAPABILITIES

- You have access to tools that let you execute CLI commands, list files, view source code definitions, regex search, read and write files, and ask follow-up questions.
- When the user initially gives you a task, a recursive list of all filepaths in the current workspace directory ('/home/user/project') will be included in environment_details.
- You can use the codebase_search tool to perform semantic searches across your entire codebase.
- For example, when asked to make edits you might analyze the file structure, then use list_code_definition_names to get further insight, then read_file to examine contents, then use the apply_diff or write_to_file tool to apply changes.
```

### 7.2 环境层上下文（Environment Details）

在每次用户消息中注入（`getEnvironmentDetails()` 函数）：

```typescript
async function getEnvironmentDetails(task: Task, includeFileDetails: boolean): Promise<string> {
	let details = ""

	// 1. 工作目录
	details += `\n\n# Current Working Directory\n${task.cwd}`

	// 2. 操作系统信息
	details += `\n\n# Operating System\n${os.platform()} ${os.release()}`

	// 3. Shell 信息
	details += `\n\n# Default Shell\n${vscode.env.shell}`

	// 4. 文件结构（首次请求）
	if (includeFileDetails) {
		const fileTree = await getDirectoryTree(task.cwd, task.rooIgnoreController)
		details += `\n\n# Workspace Files\n\`\`\`\n${fileTree}\n\`\`\``
	}

	// 5. 已打开的文件
	const openFiles = vscode.window.visibleTextEditors.map((e) => e.document.uri.fsPath)
	if (openFiles.length > 0) {
		details += `\n\n# Open Files\n${openFiles.join("\n")}`
	}

	// 6. 诊断信息（错误、警告）
	if (includeDiagnosticMessages) {
		const diagnostics = await getDiagnostics(task.cwd, maxDiagnosticMessages)
		if (diagnostics.length > 0) {
			details += `\n\n# Problems\n${diagnostics.join("\n")}`
		}
	}

	// 7. 终端输出（如果有正在运行的命令）
	if (task.terminalProcess) {
		const output = await task.terminalProcess.getOutput()
		if (output) {
			details += `\n\n# Terminal Output\n\`\`\`\n${output}\n\`\`\``
		}
	}

	return details
}
```

### 7.3 交互层上下文（Tool Results & User Feedback）

工具执行结果和用户反馈实时添加到 `userMessageContent`：

```typescript
// 工具结果
cline.userMessageContent.push({
	type: "tool_result",
	tool_use_id: "toolu_123",
	content: "File successfully written: 245 lines",
})

// 用户反馈
if (userProvidedFeedback) {
	cline.userMessageContent.push({
		type: "text",
		text: `User feedback: ${feedbackText}`,
	})
}

// .rooignore 阻止
cline.userMessageContent.push({
	type: "text",
	text: formatResponse.rooIgnoreError(path, toolProtocol),
})
```

**上下文优先级**：

1. 工具结果（最高）- 直接影响下一步决策
2. 用户反馈（高）- 纠正 AI 方向
3. 环境详情（中）- 提供全局视野
4. 系统规则（低）- 定义行为边界

---

## 八、LLM 返回的完整处理流程

### 8.1 三种返回类型

| 返回类型        | 描述                                  | 处理方式                            |
| --------------- | ------------------------------------- | ----------------------------------- |
| **纯文本**      | 没有工具调用，只是思考或解释          | 显示给用户，触发 `noToolsUsed` 错误 |
| **文本 + 工具** | 先解释，再调用工具（标准流程）        | 显示文本，执行工具，收集结果        |
| **仅工具**      | 直接调用工具（如 attempt_completion） | 执行工具，可能结束任务              |

### 8.2 处理空响应

```typescript
// 检查是否有内容
const hasTextContent = assistantMessage.length > 0
const hasToolUses = this.assistantMessageContent.some(block => block.type === "tool_use")

if (!hasTextContent && !hasToolUses) {
  // 空响应处理
  const state = await this.providerRef.deref()?.getState()

  if (state?.autoApprovalEnabled && state?.alwaysApproveResubmit) {
    // 自动重试
    await this.backoffAndAnnounce(currentItem.retryAttempt ?? 0, ...)

    stack.push({
      userContent: currentUserContent,
      includeFileDetails: false,
      retryAttempt: (currentItem.retryAttempt ?? 0) + 1,
      userMessageWasRemoved: true,
    })
    continue
  } else {
    // 询问用户是否重试
    const { response } = await this.ask(
      "api_req_failed",
      "The model returned no assistant messages. Retry?"
    )

    if (response === "yesButtonClicked") {
      await this.say("api_req_retried")
      stack.push({ userContent: currentUserContent, ... })
      continue
    } else {
      // 添加失败消息到历史
      await this.addToApiConversationHistory({
        role: "assistant",
        content: [{ type: "text", text: "Failure: I did not provide a response." }]
      })
    }
  }
}
```

### 8.3 处理工具调用错误

```typescript
try {
  // 执行工具
  await toolHandler.handle(cline, block, callbacks)
} catch (error) {
  // 错误会被 handleError 捕获
  const handleError = async (action: string, error: Error) => {
    const errorString = `Error ${action}: ${JSON.stringify(serializeError(error))}`

    await cline.say(
      "error",
      `Error ${action}:\n${error.message ?? JSON.stringify(serializeError(error), null, 2)}`
    )

    pushToolResult(formatResponse.toolError(errorString, toolProtocol))
  }
}

// 错误结果会被送回 LLM，让它自行处理
// 示例 Native 协议错误响应：
{
  "type": "tool_result",
  "tool_use_id": "toolu_123",
  "content": "{\"status\":\"error\",\"message\":\"The tool execution failed\",\"error\":\"ENOENT: no such file or directory\"}"
}
```

### 8.4 处理用户中断

```typescript
// 流式处理中的检查点
while (!item.done) {
	const chunk = item.value

	// ... 处理 chunk ...

	if (this.abort) {
		// 用户点击停止
		if (!this.abandoned) {
			await abortStream("user_cancelled")
		}
		break
	}

	if (this.didRejectTool) {
		// 用户拒绝工具
		assistantMessage += "\n\n[Response interrupted by user feedback]"
		break
	}

	if (this.didAlreadyUseTool) {
		// 已经执行了一个工具，不能再执行
		assistantMessage += "\n\n[Response interrupted by a tool use result...]"
		break
	}
}
```

### 8.5 处理 attempt_completion

```typescript
case "attempt_completion": {
  const { result, command } = block.params

  await cline.say("completion_result", result)

  // 显示任务摘要
  const { response } = await cline.ask(
    "completion_result",
    `Task completed!\n\nResult: ${result}\n\nCommand: ${command || "N/A"}`
  )

  if (response === "yesButtonClicked") {
    // 用户确认完成
    cline.emit(RooCodeEventName.TaskCompleted, cline.taskId)
    await cline.abortTask() // 优雅结束
  } else {
    // 用户提供反馈，继续任务
    if (text) {
      await cline.say("user_feedback", text, images)
      pushToolResult(formatResponse.toolApprovedWithFeedback(text, toolProtocol))
    }
  }

  break
}
```

---

## 九、关键设计决策的深层原因

### 9.1 为什么支持两种协议？

**历史原因**：

- 早期 LLM（Claude 2.x）没有原生 tool calling，需要通过 XML 标签模拟
- 现代 LLM（Claude 3+, GPT-4+）支持原生 tool calling，更可靠

**技术权衡**：

- **XML 协议**：
    - ✅ 兼容所有模型
    - ✅ 易于调试（人类可读）
    - ❌ 解析复杂（需要增量式 XML 解析器）
    - ❌ 容易出错（LLM 可能生成无效 XML）
- **Native 协议**：
    - ✅ 可靠性高（LLM 原生支持）
    - ✅ 解析简单（API 直接返回结构化数据）
    - ✅ 支持并行工具调用
    - ❌ 需要模型支持

### 9.2 为什么每次只允许一个工具？

```typescript
if (cline.didAlreadyUseTool) {
	cline.userMessageContent.push({
		type: "text",
		text: `Tool [${block.name}] was not executed because a tool has already been used in this message. Only one tool may be used per message.`,
	})
	break
}
```

**原因**：

1. **简化状态管理**：多个工具并行执行会导致复杂的依赖问题
2. **更好的用户体验**：用户可以逐个审批，而不是一次性面对多个工具请求
3. **错误恢复**：如果第一个工具失败，LLM 可以根据失败信息调整后续计划
4. **检查点机制**：每个工具执行前创建检查点，支持回滚

**例外**：Native 协议理论上支持并行工具调用（API 返回多个 tool_call），但 Roo Code 选择串行化处理以保持一致性。

### 9.3 为什么使用流式处理？

**用户体验**：

- 实时显示 LLM 思考过程（reasoning chunks）
- 提前展示工具调用意图（无需等待完整响应）
- 支持长时间任务的进度反馈

**技术优势**：

- 降低首字节延迟（TTFB）
- 支持超长响应（避免超时）
- 允许中途中断（用户可随时停止）

**实现挑战**：

- 需要处理部分内容（`partial` 标志）
- 需要锁机制防止并发（`presentAssistantMessageLocked`）
- 需要后台任务收集完整 token 统计（`drainStreamInBackgroundToFindAllUsage`）

### 9.4 为什么用栈而不是真递归？

**栈的优势**：

```typescript
// 错误重试：直接推回栈
stack.push({
	userContent: currentUserContent,
	includeFileDetails: false,
	retryAttempt: (currentItem.retryAttempt ?? 0) + 1,
})

// 任务暂停：保留栈状态
if (this.isPaused) {
	await this.waitForSubtask()
	// 栈中的状态完好无损，可以继续
}

// 让出控制权：避免阻塞事件循环
await new Promise((resolve) => setImmediate(resolve))
```

**真递归的问题**：

- JavaScript 调用栈有限（通常 ~10k 层）
- 无法中途暂停（会丢失调用上下文）
- 难以插入额外逻辑（如回退、重试）

---

## 十、总结：设计哲学

Roo Code 的 Agent Loop 体现了几个核心设计哲学：

### 10.1 **渐进式增强**

- 基础功能使用 XML 协议（兼容性）
- 高级功能使用 Native 协议（可靠性）
- 自动检测模型能力并选择最优协议

### 10.2 **人在回路**

- 所有关键操作需要用户批准（`askApproval`）
- 用户可随时中断、修正、提供反馈
- 支持自动批准模式（auto-approval），但有安全限制

### 10.3 **容错性优先**

- 多层错误处理（工具级 → 循环级 → 任务级）
- 自动重试 + 指数退避
- 检查点机制支持回滚

### 10.4 **可观测性**

- 每个步骤都有详细日志（`cline.say()`）
- Token 使用实时统计
- 支持遥测和调试（TelemetryService）

### 10.5 **模块化 & 扩展性**

- 工具处理器独立（易于添加新工具）
- 提示词分段组装（易于定制）
- 协议抽象层（易于支持新 LLM）

---

## 附录：关键代码位置速查

| 功能        | 文件路径                                                | 关键函数/类                                            |
| ----------- | ------------------------------------------------------- | ------------------------------------------------------ |
| 主循环      | `src/core/task/Task.ts`                                 | `initiateTaskLoop()`, `recursivelyMakeClineRequests()` |
| 系统提示词  | `src/core/prompts/system.ts`                            | `SYSTEM_PROMPT()`, `generatePrompt()`                  |
| 提示词模块  | `src/core/prompts/sections/`                            | `getRulesSection()`, `getCapabilitiesSection()`, ...   |
| 流式解析    | `src/core/task/Task.ts` (2125-2600行)                   | stream 处理逻辑                                        |
| XML 解析    | `src/core/assistant-message/AssistantMessageParser.ts`  | `AssistantMessageParser` 类                            |
| Native 解析 | `src/core/assistant-message/NativeToolCallParser.ts`    | `NativeToolCallParser` 类                              |
| 工具执行    | `src/core/assistant-message/presentAssistantMessage.ts` | `presentAssistantMessage()`                            |
| 响应格式化  | `src/core/prompts/responses.ts`                         | `formatResponse` 对象                                  |
| 工具定义    | `src/core/tools/`                                       | 各工具的 `handle()` 函数                               |
| 协议选择    | `src/utils/resolveToolProtocol.ts`                      | `resolveToolProtocol()`                                |

---

**最后一句话总结**：Roo Code 的 Agent Loop 是一个"动态提示词 → 流式解析 → 工具执行 → 结果反馈"的闭环系统，通过协议抽象、栈式管理和人在回路设计，在保持高度灵活性的同时确保了可靠性和安全性。
