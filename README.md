# TM Criminal Psychology BERTopic

범죄심리학 연구 논문 초록을 대상으로 텍스트 마이닝과 토픽 모델링을 수행한 분석 프로젝트입니다.  
초록 데이터를 정제한 뒤 `TF-IDF`, `spaCy`, `SBERT`, `UMAP`, `HDBSCAN`, `BERTopic`, `c-TF-IDF`, `MMR`을 활용해 주요 연구 주제를 탐색하고, GPT 기반 토픽 제목 비교로 해석을 보완했습니다.

<p align="center">
  <img src="assets/pipeline.svg" alt="Text Mining and Topic Modeling Workflow" width="920">
</p>

## Overview

이 프로젝트는 범죄심리학 분야 학술 논문의 초록에서 반복적으로 등장하는 핵심어와 잠재 토픽을 찾기 위해 진행되었습니다. 단순 키워드 빈도 분석을 넘어 문장 임베딩, 차원 축소, 밀도 기반 클러스터링, BERTopic 기반 토픽 모델링을 결합해 초록 간 의미적 유사성과 연구 주제 구조를 함께 확인했습니다.

분석은 크게 두 흐름으로 구성됩니다.

- **Main modeling pipeline**: 초록 데이터 정제 → 문장 임베딩 → 차원 축소 → 문서 클러스터링
- **Supporting analysis**: 정제된 텍스트의 어휘 탐색과 클러스터 결과 기반 토픽 해석

## Workflow

| 단계 | 내용 | 사용 방법 |
| --- | --- | --- |
| `01` Abstract Corpus | 범죄심리 논문 초록 데이터 로드 | `tmcp.csv` |
| `02` Text Cleaning | 결측치, 중복, 특수문자, 공백 정리 | pandas, regex |
| `A` Lexical Exploration | 정제 텍스트 기반 보조 어휘 분석 | TF-IDF, spaCy, MMR |
| `03` Sentence Embedding | 초록 문장을 의미 벡터로 변환 | SBERT, `all-MiniLM-L6-v2` |
| `04` Dimension Reduction | 고차원 임베딩을 2차원으로 축소 | UMAP |
| `05` Document Clusters | 의미적으로 유사한 초록 군집화 | HDBSCAN |
| `B` Topic Modeling & Interpretation | 클러스터별 토픽과 대표 키워드 도출 | BERTopic, c-TF-IDF, MMR, GPT 비교 |

## Key Features

- 범죄심리학 논문 초록 중심의 텍스트 마이닝
- TF-IDF 기반 핵심 단어 추출 및 시각화
- spaCy를 활용한 형태소, 품사, 의존성 분석
- Sentence-BERT 기반 문장 임베딩 생성
- UMAP을 활용한 임베딩 공간 시각화
- HDBSCAN 기반 문서 클러스터링
- BERTopic과 c-TF-IDF를 활용한 토픽 모델링
- MMR 기반 대표 키워드 다양성 보완
- GPT 기반 토픽 제목과 BERTopic 결과 비교

## Results

노트북에서는 다음과 같은 범죄심리 관련 토픽이 도출되었습니다.

| 예시 토픽 | 설명 |
| --- | --- |
| Interrogation and Confessions | 신문 기법, 허위 자백, 무고 주장 |
| Gender Dynamics in Assault | 성폭력 피해와 젠더 차이 |
| Eyewitness Reliability | 목격자 식별과 진술 신뢰도 |
| Cybersecurity | 네트워크, 소셜미디어, 정보보안 관련 범죄 |
| Affective Processing in Psychopathy | 사이코패시와 공감, 정서 처리 결함 |
| Criminal Profiling | 범죄 행동의 심리적, 행동적 모델링 |
| Juvenile Justice | 청소년 비행과 범죄 예방 |
| Forensic Science in Legal Proceedings | 법적 판단에서 법과학 증거와 전문가 증언 |

## Repository Structure

| 파일 | 설명 |
| --- | --- |
| `정보융합학부_최현준(2020204040).ipynb` | 전체 분석 과정이 담긴 Jupyter Notebook |
| `정보융합학부_최현준_텍스트마이닝_HW.pdf` | 과제 제출용 결과 PDF |
| `assets/pipeline.svg` | README용 분석 파이프라인 다이어그램 |
| `README.md` | 프로젝트 설명 문서 |

> Note: 노트북은 `tmcp.csv`를 입력 데이터로 사용합니다. 현재 저장소에는 원본 CSV가 포함되어 있지 않으므로, 재실행하려면 같은 이름의 CSV 파일을 프로젝트 루트에 준비해야 합니다.

## Getting Started

### 1. Install Dependencies

Python 3.9 이상 환경을 권장합니다.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn spacy bertopic transformers sentence-transformers umap-learn hdbscan
python -m spacy download en_core_web_sm
```

### 2. Prepare Data

프로젝트 루트에 `tmcp.csv` 파일을 배치합니다. 노트북은 `Abstract` 컬럼을 기준으로 초록 텍스트를 처리합니다.

```text
TM-criminal-psychology-bertopic/
├── tmcp.csv
├── 정보융합학부_최현준(2020204040).ipynb
├── 정보융합학부_최현준_텍스트마이닝_HW.pdf
├── assets/
│   └── pipeline.svg
└── README.md
```

### 3. Run Notebook

Jupyter Notebook 또는 JupyterLab에서 아래 파일을 열고 위에서부터 순서대로 실행합니다.

```text
정보융합학부_최현준(2020204040).ipynb
```

실행 과정에서 다음 결과 파일이 생성될 수 있습니다.

- `morphology_analysis.csv`
- `cluster_topics.csv`

## Tech Stack

`Python` · `pandas` · `NumPy` · `scikit-learn` · `spaCy` · `SentenceTransformers` · `UMAP` · `HDBSCAN` · `BERTopic` · `Matplotlib` · `Seaborn`

## Project Significance

이 프로젝트는 범죄심리학 문헌의 초록을 의미 기반으로 군집화하고, 각 군집을 토픽 단위로 해석하는 탐색적 문헌 분석 사례입니다. BERTopic이 도출한 키워드와 GPT 기반 제목 생성을 함께 비교함으로써, 모델 결과를 사람이 이해하기 쉬운 연구 주제로 정리하는 과정을 보여줍니다.
