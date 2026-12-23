# 明鉴 · 在线考试系统
# 源码获取：https://mbd.pub/o/bread/YZaZmJdraA==

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square\&logo=python\&logoColor=white)

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square\&logo=fastapi\&logoColor=white)

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square\&logo=react\&logoColor=black)

![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square\&logo=mysql\&logoColor=white)

![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square\&logo=redis\&logoColor=white)

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square\&logo=docker\&logoColor=white)

前后端分离的在线考试系统，覆盖 **学生答题 → 自动判分 → AI 主观题评分 → 教师复核 → 成绩分析** 的完整闭环。

> **毕业设计 / 课程设计合作**：这是一套可直接运行、可讲解、可二次开发的完整项目，不是静态页面或半成品 Demo。如果你正在找毕设选题或需要按需求定制开发，请跳到 [毕业设计合作](#毕业设计合作)。

---

## 这个项目适合做什么毕设

| 关注点         | 本项目对应的实现                                          |
| ----------- | ------------------------------------------------- |
| 不想做「增删改查套壳」 | AI 主观题评分引擎：结构化输出、三层校验、并发任务队列、防 Prompt 注入          |
| 需要完整业务闭环    | 管理员 / 教师 / 学生三角色，22 个功能页面，5 种题型，从组卷到成绩导出          |
| 答辩要能现场跑起来   | `docker compose up -d --build` 一键启动，自动建库建表并写入演示数据 |
| 论文需要写技术难点   | 异步任务仲裁（`SKIP LOCKED`）、锁续期、指数退避、教师覆盖优先、结构化契约校验     |
| 想在此基础上扩展    | 分层清晰（API / Service / Model / Worker），前后端均有测试与 CI  |

代码规模：后端 72 个 Python 模块、前端 111 个 TS/TSX 文件、初始化 SQL 1134 行。

## 界面预览

极简专业版 UI，无装饰动效，表格与图表信息密度较高。

| 登录页                                                         | 管理员控制台                                                                   |
| ----------------------------------------------------------- | ------------------------------------------------------------------------ |
| ![登录页](screenshots/v2-professional-2026-12-23/01-login.png) | ![管理员控制台](screenshots/v2-professional-2026-12-23/02-admin-dashboard.png) |

| 成绩分析与报表                                                                | 教师阅卷                                                                   |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| ![成绩分析](screenshots/v2-professional-2026-12-23/09-admin-analytics.png) | ![教师阅卷](screenshots/v2-professional-2026-12-23/15-teacher-grading.png) |

| 学生在线答题                                                                     | 考试监控                                                                    |
| -------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| ![学生答题](screenshots/v2-professional-2026-12-23/20-student-exam-taking.png) | ![考试监控](screenshots/v2-professional-2026-12-23/10-admin-proctoring.png) |

完整 22 张页面截图见 [`screenshots/v2-professional-2026-12-23/`](screenshots/v2-professional-2026-12-23/)。

## 核心亮点：AI 主观题自动评分

基于 [Pydantic-AI](https://github.com/pydantic/pydantic-ai) 构建，学生交卷后由后台 Worker 异步批改简答题，不阻塞交卷请求。

- **评分要点（Rubric）驱动**：教师创建简答题时可配置评分要点（如「封装的定义与作用 6 分」），AI 按要点逐项打分并给出理由；未配置时结合参考答案与解析整体评分。
- **结构化输出契约**：`output_type=AiGradingResult` 强制返回总分、分项得分、逐项理由与置信度，字段约束（`score ≥ 0`、`confidence ∈ [0,1]`）由 Pydantic 保证。
- **三层校验 + 自动修复**：结构化契约 → 字段约束 → 题目业务校验（分项和 = 总分、单项不超限、rubric 全覆盖），非法输出触发模型修复重试（最多 2 次），异常结果不落库。
- **并发任务队列**：数据库持久化任务表 + 独立 Worker 消费，`SKIP LOCKED` 原子领取、长任务锁续期、指数退避重试，进程重启后未完成任务自动恢复；AI 服务不可用时学生仍可正常交卷。
- **教师覆盖优先**：AI 分数自动生效；教师改分后标记「教师复核」，后续完成的 AI 任务永不覆盖人工分数，改分须填写原因。
- **防 Prompt 注入**：学生答案在系统提示中标记为「不可信内容」，模型被要求忽略其中任何修改评分规则的指令。
- **模型无关**：只需配置 `AI_BASE_URL` / `AI_API_KEY` / `AI_MODEL` 即可切换 OpenAI、DeepSeek、通义千问等任意 OpenAI 兼容服务，业务代码不用改。

```text
学生交卷
  ├─ 客观题：系统立即自动判分
  └─ 主观题：创建 AI 评分任务 → 交卷请求立即返回
                        │
                        ▼
      后台 Worker 领取任务（SKIP LOCKED）→ 调用 AI 评分 Agent
                        │
                        ▼
      三层校验（结构化契约 → 字段约束 → 题目业务校验）
                        │
                        ▼
      写入 AI 分数 / 理由 / 置信度 → 更新考试总分
                        │
                        ▼
      教师阅卷：查看评分依据 → 采纳或改分（记录原因）
```

## 功能特性

### 学生端

- 考试列表与开考（限定时段、考试时长）
- 在线答题：单选 / 多选 / 判断 / 填空 / 简答五种题型
- 答案每 30 秒自动保存、倒计时自动交卷
- 切屏检测：记录切换次数，超限触发警示并影响成绩
- 成绩记录：查看分数、AI 评分理由与分项明细

### 教师端

- 课程管理、考试创建 / 编辑 / 发布、题库与组卷（含简答题评分要点）
- 阅卷管理：客观题自动判分、主观题 AI 评分 + 人工复核、终评
- 数据统计：ECharts 可视化看板、成绩导出 Excel

### 管理员端

- 用户管理（学生 / 教师 / 管理员增删改查）
- 班级管理、教师授课科目分配
- 全局数据仪表盘、考试监控与导出

## 技术栈

| 层     | 技术                                                                            |
| ----- | ----------------------------------------------------------------------------- |
| 前端    | React 19 · Ant Design 6 · Tailwind CSS 3 · Zustand · React Router 7 · ECharts |
| 后端    | FastAPI · SQLAlchemy 2.0（异步）· Pydantic v2 · PydanticAI                        |
| 数据库   | MySQL 8（asyncmy 驱动）                                                           |
| 缓存    | Redis                                                                         |
| 认证    | JWT（python-jose）+ bcrypt 密码加密                                                 |
| 测试    | 前端 Vitest · 后端 pytest · 压测 Locust                                             |
| 构建与部署 | Vite 8 · uv · Docker Compose · GitHub Actions                                 |

## 快速开始

### Docker 一键启动（推荐，适合答辩演示）

```bash
docker compose up -d --build
docker compose logs -f backend
```

- 前端：<http://localhost:3000>
- 接口文档（Swagger UI）：<http://localhost:8000/docs>
- 停止（保留数据）：`docker compose down`
- 重置演示数据：`docker compose down -v && docker compose up -d --build`

本地 `backend/.env`（如有）会被自动载入 AI 配置；`JWT_SECRET_KEY` 写在根目录 `.env`（未设置时使用 compose 内置开发默认值），数据库与 Redis 地址由 compose 自动覆盖为容器内地址。

### 本地启动（开发调试）

环境要求：Python >= 3.12（推荐 [uv](https://docs.astral.sh/uv/)）、Node.js >= 18、MySQL 8.x、Redis。

```bash
# 后端
cd backend
uv sync
cp .env.example .env      # 填入 MySQL / Redis 连接信息，按需配置 AI 模型
uv run uvicorn app.main:app --reload --port 8000

# 前端（另开终端）
cd frontend
npm install
npm start
```

启动后端时会自动执行 [backend/sql/init.sql](backend/sql/init.sql)：

- 按 `DATABASE_URL` 自动建库；11 张表全部 `CREATE TABLE IF NOT EXISTS`，老库缺失的列 / 索引 / 外键自动补齐；
- 仅在数据库为空时写入演示账号、课程、考试与答题记录，重复启动不会覆盖已有数据。

AI 评分 Worker 随后端生命周期自动启动，无需单独运行。

### 演示账号

密码均为 `Password123!`：

| 账号                                | 角色  | 说明                       |
| --------------------------------- | --- | ------------------------ |
| `demo_admin`                      | 管理员 | 管理用户 / 班级 / 科目           |
| `demo_teacher_01` ~ `06`          | 教师  | 课程、考试、阅卷与统计              |
| `demo_student_01` ~ `60`          | 学生  | 60 名学生，分属 5 个班级          |
| `seed_computer_admin`             | 管理员 | 计算机专业演示数据管理员             |
| `seed_computer_teacher`           | 教师  | 计算机网络 / Python / Java 课程 |
| `seed_computer_student_01` ~ `03` | 学生  | 李明、王芳、赵磊                 |

## 项目结构

```text
examine_online/
├── backend/
│   ├── app/
│   │   ├── api/            # 路由层（auth / users / courses / exams / questions / grading / statistics / monitor）
│   │   ├── models/         # SQLAlchemy 数据模型（含 ai_grading_task）
│   │   ├── schemas/        # Pydantic 校验模型（含 AiGradingResult 契约）
│   │   ├── services/       # 业务逻辑层（含 ai_grading_agent / ai_grading_service）
│   │   ├── workers/        # 后台任务（ai_grading_worker 常驻协程）
│   │   ├── utils/          # JWT、权限、响应封装
│   │   ├── db_init.py      # 启动时自动执行 init.sql
│   │   └── main.py         # 应用入口
│   ├── loadtest/           # Locust 压测脚本
│   ├── sql/                # 一键初始化脚本（建库 + 建表 + 演示数据）
│   ├── tests/              # 后端测试
│   └── pyproject.toml      # uv 依赖管理
├── frontend/
│   └── src/
│       ├── api/            # axios 接口封装
│       ├── components/     # 共享组件（Layout / StatusTag / QuestionRenderer 等）
│       ├── pages/          # Admin / Teacher / Student / Login / Dashboard / Analytics
│       ├── store/          # Zustand 状态管理
│       └── theme/          # 主题令牌与图表配色
├── screenshots/            # 新版界面截图（22 张）
├── docs/                   # 补充文档
└── .github/workflows/      # CI 工作流
```

## 环境变量

完整模板见 [backend/.env.example](backend/.env.example)，主要配置项：

| 变量                                                 | 说明                                                                 |
| -------------------------------------------------- | ------------------------------------------------------------------ |
| `DATABASE_URL`                                     | MySQL 连接串，如 `mysql+asyncmy://user:pass@localhost:3306/exam_system` |
| `REDIS_URL`                                        | Redis 连接串，如 `redis://localhost:6379/0`                             |
| `JWT_SECRET_KEY`                                   | JWT 签名密钥，生产环境务必替换为强随机值                                             |
| `AI_BASE_URL` / `AI_API_KEY` / `AI_MODEL`          | AI 评分模型（OpenAI 兼容接口），密钥仅存于后端                                       |
| `AI_TIMEOUT_SECONDS`                               | 单次 AI 调用超时，默认 60                                                   |
| `AI_MAX_RETRIES`                                   | 输出修复重试次数，默认 2                                                      |
| `AI_WORKER_POLL_SECONDS` / `AI_WORKER_CONCURRENCY` | Worker 轮询间隔与并发数，默认 1.0 / 4                                         |

## 测试与 CI

```bash
# 后端（pytest）
cd backend && uv run pytest

# 前端（Vitest，37 个测试文件 / 252 项测试）
cd frontend && npm test

# 前端类型检查
cd frontend && npm run typecheck

# 压测（Locust）
cd backend/loadtest && uv run locust -f locustfile.py
```

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) 在 Push / PR 时自动执行后端编译检查与前端生产构建。

---

## 毕业设计合作

如果你正在为本科毕设选题，或者已有题目但需要一个能跑通、能讲清、能扩展的系统作为基础，可以联系我聊需求。

**适合的情况**

- 计算机 / 软件工程专业毕设，需要一个功能完整、有一定技术深度的 Web 系统
- 想在本项目基础上调整业务方向或增减模块（不必从零搭框架）
- 需要源码讲解、本地 / 服务器部署协助、答辩演示准备

**可定制方向**（均基于现有架构扩展，不推倒重来）

- 组卷策略：随机抽题、按知识点 / 难度均衡组卷、试卷模板
- 监考增强：人脸核验、摄像头抓拍、IP / 设备限制、异常行为告警
- 评分模型：接入学校私有模型或本地开源大模型，调整 Rubric 与复核流程
- 教务流程：补考、缓考、成绩复核审批、教学班与课程排课
- 工程配套：部署到云服务器、接口文档整理、答辩演示脚本与代码结构讲解

**合作方式**

- 先沟通题目范围、学院要求与时间节点，再确认可行方案和交付内容
- 交付包含完整源码、数据库初始化脚本、启动说明与必要的代码讲解
- 支持按需求做功能增减与界面调整

**联系方式**

>
> - 微信 / QQ：`hyybyzd`
>
> 也可以通过本仓库 Issue 留言，注明「毕设咨询 + 学校/专业 + 需要的功能」。

本项目原为本科毕业设计作品，仅供学习与交流；使用本项目完成毕业设计时，请遵守所在院校的学术规范，独立撰写论文并理解所提交的代码。

## 许可证

仅供学习交流使用，转载请注明来源。
