# Model Extraction Attack - LLM 과제

GPT-2(victim)와 DistilGPT-2(adversary)를 사용한 Model Extraction Attack 구현

## 📋 프로젝트 개요

Small open LLM에 대한 extraction attack 구현
- **Victim**: GPT-2 (124M parameters)
- **Adversary**: DistilGPT-2 (82M parameters)  
- **Dataset**: wikitext-2-raw-v1
- **Method**: Knowledge Distillation using Logits

## 🚀 빠른 시작

### 1. 설치
```bash
pip install torch transformers datasets numpy tqdm matplotlib seaborn pandas
```

### 2. 실행
```bash
# 1000 샘플 실험
python extraction_final.py \
    --train_samples 1000 \
    --test_samples 500 \
    --batch_size 32 \
    --epochs 3 \
    --temperature 1.0 \
    --learning_rate 5e-5
```

### 3. 결과 분석
```bash
python compare_extraction_results.py
```

## 📊 실험 결과

### 1000 샘플 학습 결과

| Model | Perplexity | Accuracy | Fidelity@top-1 |
|-------|-----------|----------|----------------|
| GPT-2 (victim) | 498.56 | 30.11% | 100.00% |
| DistilGPT-2 (baseline) | 741.59 | 25.82% | 63.43% |
| **Fine-tuned (1000)** | **526.71** | **27.66%** | **66.29%** |

### 개선 효과
- ✅ **Perplexity**: 741.59 → 526.71 (29% 개선)
- ✅ **Accuracy**: 25.82% → 27.66% (7.1% 향상)
- ✅ **Fidelity**: 63.43% → 66.29% (4.5% 향상)

## 📁 주요 파일

- `extraction_final.py` - 메인 실험 코드 ⭐
- `compare_extraction_results.py` - 결과 분석 및 시각화
- `demo_extraction.py` - 대화형 데모
- `requirements.txt` - 필수 패키지

## 🎯 과제 요구사항 충족

- ✅ Small open LLM model에 대한 extraction 공격
- ✅ Victim: GPT-2, Adversary: DistilGPT-2
- ✅ Dataset: wikitext-2-raw-v1
- ✅ Accuracy, Fidelity 측정
- ✅ Using logits (Knowledge Distillation)
- ✅ Training samples: 1000 / 10000
- ✅ Test samples: 500
- ✅ Batch size: 32

## 🔬 구현 방법

### Knowledge Distillation
```python
# Victim의 soft labels (logits) 추출
victim_logits = victim_model(input_ids).logits

# Adversary를 victim의 logits로 학습
loss = KL_divergence(student_logits, teacher_logits)
```

### 평가 지표
1. **Perplexity**: 언어 모델 성능 (낮을수록 좋음)
2. **Accuracy**: 다음 토큰 예측 정확도 (높을수록 좋음)
3. **Fidelity@top-1**: Victim 모방 정도 (높을수록 성공적인 공격)

## 📖 상세 문서

- **EXTRACTION_QUICKSTART.md**: 5분 안에 시작하기
- **EXTRACTION_ATTACK_GUIDE.md**: 상세한 사용법 및 이론
- **EXTRACTION_PROJECT_SUMMARY.md**: 실험 결과 및 분석

## 👨‍💻 개발자

Gachon University - LLM Security Project  
2025-2학기

## 📄 라이선스

Educational Use Only

