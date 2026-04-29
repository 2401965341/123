import os
import json
from typing import List, Dict, Any, Callable


# =========================
# 1. LLM 接口（可替换）
# =========================
class LLM:
    """
    默认使用 OpenAI，如果没有 key，则使用简化规则模拟
    """
    def __init__(self):
        self.api_key = os.getenv("OPENAI_API_KEY")

    def chat(self, prompt: str) -> str:
        if self.api_key:
            from openai import OpenAI
            client = OpenAI(api_key=self.api_key)

            resp = client.chat.completions.create(
                model="gpt-4o-mini",
                messages=[
                    {"role": "system", "content": "You are an AI agent."},
                    {"role": "user", "content": prompt}
                ]
            )
            return resp.choices[0].message.content
        else:
            # fallback mock
            return f"[MOCK LLM RESPONSE]\n{prompt}"


# =========================
# 2. 工具系统
# =========================
class ToolRegistry:
    def __init__(self):
        self.tools: Dict[str, Callable] = {
            "search": self.search,
            "calculator": self.calculator,
            "summarize": self.summarize
        }

    def run(self, tool_name: str, input_text: str):
        if tool_name not in self.tools:
            return f"Tool {tool_name} not found"
        return self.tools[tool_name](input_text)

    # 模拟搜索
    def search(self, query: str):
        return f"[SEARCH RESULT] 关于 '{query}' 的模拟检索结果..."

    # 计算器
    def calculator(self, expr: str):
        try:
            return str(eval(expr))
        except:
            return "计算错误"

    # 总结工具
    def summarize(self, text: str):
        return f"总结结果：{text[:50]}..."


# =========================
# 3. 任务拆解器
# =========================
class TaskDecomposer:
    def __init__(self, llm: LLM):
        self.llm = llm

    def decompose(self, task: str) -> List[str]:
        prompt = f"""
将以下任务拆解为步骤列表，每一步一句话：
任务：{task}

输出格式：
1. ...
2. ...
3. ...
"""
        result = self.llm.chat(prompt)

        steps = []
        for line in result.split("\n"):
            line = line.strip()
            if line and (line[0].isdigit() or line.startswith("-")):
                steps.append(line)
        return steps if steps else [task]


# =========================
# 4. Agent执行器
# =========================
class Agent:
    def __init__(self):
        self.llm = LLM()
        self.tools = ToolRegistry()
        self.decomposer = TaskDecomposer(self.llm)

    def decide_tool(self, step: str) -> str:
        step_lower = step.lower()
        if "计算" in step_lower or "算" in step_lower:
            return "calculator"
        if "搜索" in step_lower or "查询" in step_lower:
            return "search"
        if "总结" in step_lower or "整理" in step_lower:
            return "summarize"
        return "search"

    def execute(self, task: str):
        print("\n==============================")
        print(f"🎯 原始任务：{task}")
        print("==============================\n")

        steps = self.decomposer.decompose(task)

        results = []

        for i, step in enumerate(steps):
            tool = self.decide_tool(step)

            print(f"\n🔹 Step {i+1}: {step}")
            print(f"🛠 使用工具: {tool}")

            output = self.tools.run(tool, step)

            print(f"📦 输出: {output}")

            results.append(output)

        final_prompt = f"""
请根据以下步骤结果，生成最终整合答案：

{chr(10).join(results)}
"""

        final_result = self.llm.chat(final_prompt)

        print("\n==============================")
        print("🏁 最终结果：")
        print(final_result)
        print("==============================\n")

        return final_result


# =========================
# 5. 运行入口
# =========================
if __name__ == "__main__":
    agent = Agent()

    task = input("请输入任务：")
    agent.execute(task)
