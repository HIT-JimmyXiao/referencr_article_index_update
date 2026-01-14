# 期刊信息处理工具

本项目提供两个主要功能：
1. **PDF表格提取**：从PDF文件中提取表格数据并转换为Excel格式
2. **期刊等级查询**：调用easyScholar API批量查询期刊的分区、影响因子等关键信息

## 功能特性

### 1. PDF表格提取 (`pdf_to_excel.py`)
- 自动识别PDF中的表格结构
- 支持多页PDF，每页多个表格
- 自动清理空行和无效数据
- 输出为Excel格式，每个表格一个工作表

### 2. 期刊等级查询 (`get_easyscholar_index.py`)
- 批量查询期刊的JCR分区、影响因子、中科院分区等信息
- 自动识别期刊名称列
- 智能去重，避免重复查询
- **中文列名**：所有API返回的列名自动转换为中文
- **智能过滤**：自动移除缺失率>80%的列
- **优先级排序**：核心重要列（如SCI分区、IF）优先显示
- **进度可视化**：实时显示查询进度、预计剩余时间
- 支持多种期刊等级体系：
  - JCR分区（SCI、SSCI、AHCI）
  - 影响因子（当年IF、五年IF）
  - 中科院分区（基础版、升级版）
  - ESI学科分类
  - 各院校/机构等级体系
  - 自定义数据集等级

## 环境要求

- Python 3.7+
- conda环境（推荐使用ml环境）

## 快速开始

### 1. 克隆项目
```bash
git clone <your-repo-url>
cd IF
```

### 2. 安装依赖

**方法1：使用pip**
```bash
pip install -r requirements.txt
```

**方法2：使用conda（推荐）**
```bash
conda activate ml
pip install -r requirements.txt
```

### 3. 配置API密钥

**方式1：使用环境变量**
```bash
# Windows
set EASYSCHOLAR_SECRET_KEY=your_secret_key

# Linux/Mac
export EASYSCHOLAR_SECRET_KEY=your_secret_key
```

**方式2：使用配置文件**
```bash
# 复制示例配置文件
cp config.example.py config.py

# 编辑config.py，替换YOUR_SECRET_KEY为你的实际密钥
```

### 4. 准备数据文件
- 将PDF文件放在项目目录（用于PDF提取）
- 或将Excel文件（包含期刊列表）放在项目目录（用于期刊查询）

## 使用方法

### 1. PDF表格提取

```bash
# 激活conda环境（如果使用）
conda activate ml

# 运行脚本（使用默认文件名）
python pdf_to_excel.py

# 或指定输入和输出文件
python pdf_to_excel.py input.pdf output.xlsx
```

**参数说明**：
- 第一个参数：PDF文件路径（可选，默认使用项目中的PDF文件名）
- 第二个参数：输出Excel文件路径（可选，默认为 `reference.xlsx`）

**输出文件**：
- `reference.xlsx`（包含所有提取的表格）

**说明**：
- 脚本会自动识别PDF中的表格
- 每个表格会保存为独立的工作表
- 工作表命名格式：`第X页_表格Y`

### 2. 期刊等级查询

```bash
# 激活conda环境（如果使用）
conda activate ml

# 运行脚本
python get_easyscholar_index.py
```

**输入文件**：
- `reference_optimized.xlsx`（必须包含期刊名称列）

**输出文件**：
- `reference_added.xlsx`（包含原始数据+API查询结果）

**配置说明**：

在 `get_easyscholar_index.py` 中可以修改以下配置：

```python
# 输入输出文件
INPUT_XLSX = "reference_optimized.xlsx"
OUTPUT_XLSX = "reference_added.xlsx"

# 期刊名称列（如果为None，会自动检测）
JOURNAL_COL = None  # 或指定为 "期刊全称"

# API速率限制（easyScholar要求：每秒最多2次请求）
MIN_INTERVAL_SEC = 0.55

# 网络重试配置
MAX_RETRIES = 4
TIMEOUT_SEC = 12
```

**API密钥配置**：

easyScholar API密钥需要通过以下方式之一配置：

**方法1：使用环境变量（推荐）**
```bash
# Windows
set EASYSCHOLAR_SECRET_KEY=your_secret_key

# Linux/Mac
export EASYSCHOLAR_SECRET_KEY=your_secret_key
```

**方法2：使用配置文件**
1. 复制示例配置文件：
   ```bash
   cp config.example.py config.py
   ```
2. 编辑 `config.py`，将 `YOUR_SECRET_KEY` 替换为你的实际API密钥
3. `config.py` 已被 `.gitignore` 忽略，不会提交到GitHub

**获取API密钥**：
- 登录 [easyScholar官网](https://www.easyscholar.cc)
- 进入个人中心 -> API密钥
- 复制你的SecretKey

## 输出列说明

### 核心列（按优先级排序）

#### JCR指标
- `JCR_SCI分区`：SCI分区（Q1/Q2/Q3/Q4）
- `JCR_SSCI分区`：SSCI分区
- `JCR_AHCI分区`：A&HCI分区
- `JCR_IF`：影响因子
- `JCR_五年IF`：五年影响因子
- `JCR_JCI分区`：JCI指数分区

#### 中科院分区
- `中科院基础版分区`：中科院SCI基础版分区
- `中科院升级版分区`：中科院SCI升级版分区
- `中科院升级版Top`：中科院升级版Top分区
- `中科院升级版小类分区`：中科院升级版小类分区
- `中科院预警`：中科院预警等级

#### 其他
- `ESI学科`：ESI学科分类
- `选中_*`：easyScholar扩展端选中的数据集
- `自定义_*`：用户自定义的数据集等级
- `*大学/机构`：各院校/机构的期刊等级

### 数据质量
- 自动过滤缺失率>80%的列
- 保留的列按重要性排序
- 所有列名均为中文，便于阅读和使用

## 注意事项

1. **API速率限制**：
   - easyScholar API限制：每秒最多2次请求
   - 脚本已内置速率控制，请勿修改 `MIN_INTERVAL_SEC` 为小于0.5的值

2. **网络稳定性**：
   - 脚本包含自动重试机制（最多4次）
   - 如果网络不稳定，查询时间会相应延长

3. **数据准确性**：
   - 期刊名称必须准确，建议使用"期刊全称"
   - API返回的数据以easyScholar官网为准

4. **文件格式**：
   - 输入Excel文件必须是 `.xlsx` 格式
   - PDF文件必须是可提取文本的格式（非纯图片扫描版）

## 常见问题

### Q: 脚本运行很慢？
A: 这是正常的。由于API速率限制，每个期刊需要约0.55秒，304个期刊大约需要2.8分钟。脚本会显示实时进度和预计剩余时间。

### Q: 某些期刊查询失败？
A: 可能原因：
- 期刊名称不准确
- 该期刊不在easyScholar数据库中
- 网络问题（脚本会自动重试）

### Q: 如何查看详细的查询日志？
A: 脚本会实时显示每个期刊的查询状态。如果使用tqdm，进度条会显示总体进度；如果不使用tqdm，会显示每个期刊的详细信息。

### Q: 如何修改列名映射？
A: 编辑 `get_easyscholar_index.py` 中的 `COLUMN_NAME_MAPPING` 字典，添加或修改映射关系。

## 项目结构

```
.
├── pdf_to_excel.py              # PDF表格提取脚本
├── get_easyscholar_index.py     # 期刊等级查询脚本
├── requirements.txt             # Python依赖包列表
├── README.md                    # 项目说明文档
├── config.example.py            # API配置示例文件
├── .gitignore                   # Git忽略文件配置
└── [数据文件]                    # 数据文件不会被提交到GitHub
```

**注意**：
- `config.py` 文件需要用户自行创建（不会被提交）
- 所有 `.xlsx`、`.pdf` 数据文件已被 `.gitignore` 忽略
- 首次使用前，请复制 `config.example.py` 为 `config.py` 并配置API密钥

## 许可证

本项目仅供学术研究使用。

## 更新日志

### v1.0.0
- ✅ PDF表格提取功能
- ✅ easyScholar API批量查询功能
- ✅ 中文列名映射
- ✅ 缺失率过滤
- ✅ 进度可视化
- ✅ 智能列排序

## 联系方式

如有问题或建议，请通过GitHub Issues反馈。

