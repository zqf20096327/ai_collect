# covid-social-analysis

Machine-learning sentiment analysis and visualization of Weibo posts during the COVID-19 pandemic (应用机器学习分析疫情背景下的微博文本情感).

## Table of contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

## Overview

This project analyzes social media user attentiveness to COVID-19 using ML-based methods. Weibo posts and comments from the pandemic period were crawled manually, then analyzed for sentiment (手动爬取疫情背景下微博文本与评论，进行情感分析).

Three approaches were tried: clustering, an emotion dictionary, and multi-dimensional emotion analysis (分别尝试聚类、情感词典和多维度情感分析).

The main package versions are Python `3.6.10` and scikit-learn `0.24.2`.

More details are in this [blog post](https://lunarwhite.notion.site/COVID-19-fffa5d93ce2c46bf98fe2e10a7091d00) (更多细节请看此博客文章).

### Project layout

```
├───res
│   ├───input
│   │   ├───comment # 评论数据
│   │   ├───dict # 词典
│   │   ├───hot # 热词
│   │   ├───SOPMI
│   │   ├───stage # 不同阶段微博数据
│   │   └───topic # 微博数据
│   └───output
│       ├───clustering
│       │   ├───cluster-num # 聚类数
│       │   ├───image1 # 聚类分析饼图
│       │   └───image2 # 聚类数
│       ├───comment-txt # 评论数据-txt
│       ├───emotion-dict
│       │   └───image # 情感对比图
│       ├───hot
│       ├───multi-emotion
│       │   └───image # 多维情感分析图
│       └───topic-txt # 微博数据-txt
└───src
    ├───01crawling # 爬取数据
    ├───02preprocessing # 预处理
    ├───03analysis #分析
    │   ├───clustering # 聚类
    │   ├───emotion-dict # 情感词典
    │   └───multi-emotion # 多维情感
    └───04visualization # 可视化
        ├───clustering
        ├───emotion-dict
        └───multi-emotion
```

## Installation

- Clone the repository (clone repo): `git clone https://github.com/lunarwhite/covid-social-analysis.git`
- Upgrade pip (更新 pip): `pip3 install --upgrade pip`
- Create a virtual environment for the project (为项目创建虚拟环境): `conda create --name <env_name> python=3.6`
- Activate the environment (激活 env): `conda activate <env_name>`
- Install the Python dependencies (安装 Python 库依赖): `pip3 install -r requirements.txt`

## Usage

The workflow runs in four stages, matching the directories under `src`.

- Data acquisition (数据获取)
  - Crawl Weibo posts
  - Crawl Weibo comments
- Preprocessing (数据预处理)
  - Data cleaning
  - Stop-word removal
  - jieba word segmentation
  - textRank keyword analysis
- Analysis: emotion dictionary (分析-情感词典)
  - SO-PMI new-word discovery
  - Mentality dictionary expansion (心态词典扩展)
  - Mentality value calculation (心态值计算)
- Analysis: clustering (分析-聚类)
  - K-means clustering
  - DBSCAN clustering
  - Hierarchical clustering
- Analysis: multi-dimensional emotion (分析-多维度分析)
  - Multi-dimensional mentality dictionary (多维心态词典)
  - Multi-dimensional emotion analysis (多维情感分析)
- Visualization (可视化)
  - pyecharts
  - matplotlib

## License

MIT. See [LICENSE](LICENSE).
