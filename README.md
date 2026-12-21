# Transformer Study Notes

AI@Sogang PAS LLM 스터디에서 Transformer 구조를 학습하고 Harvard의 Annotated Transformer 참고 구현을 분석했다. 스터디는 순환 발표 및 코드 리뷰 중심으로 진행했다.

## 분석한 구성 요소

- Encoder–Decoder, residual connection, layer normalization
- Scaled Dot-Product Attention: softmax(QKᵀ/√dₖ)V
- Multi-head Attention: 각 head가 서로 다른 표현 부분공간에 집중
- Positional Encoding: 순서를 모델 입력에 반영
- Decoder causal mask: 미래 토큰 접근을 차단
- Label Smoothing 및 Noam learning-rate schedule
- Synthetic sequence-copy task 및 greedy decoding의 처리 흐름

## 공부한 내용

[학습 노트](notes.md)에 코드 구조와 핵심 아이디어를 정리했다. 참고 노트북은 기존 공개 교육 자료를 기반으로 한 코드 분석 자료이며, 전체 Transformer를 직접 구현하거나 별도 모델 학습 성과를 낸 것으로 주장하지 않는다.

참고 자료: [The Annotated Transformer — Harvard NLP](https://nlp.seas.harvard.edu/annotated-transformer/), Vaswani et al., *Attention Is All You Need* (2017).

## 참고 구현 원본 (공개 자료)

- [Python/Jupytext 원본 코드](reference/harvard-annotated-transformer/the_annotated_transformer.py)
- [원본 MIT 라이선스](reference/harvard-annotated-transformer/LICENSE) · [원본 의존성 목록](reference/harvard-annotated-transformer/requirements.txt)
- [Harvard NLP 공식 저장소](https://github.com/harvardnlp/annotated-transformer) · [고정 버전 Notebook](https://github.com/harvardnlp/annotated-transformer/blob/debc9fd747bb2123160a98046ad1c2d4da44a567/AnnotatedTransformer.ipynb)
- [코드 읽기 순서와 출처](reference/harvard-annotated-transformer/README.md)

원본 코드는 MIT 라이선스에 따라 수정 없이 보존한 참고 자료이다. 2026-12-21에 공식 저장소 커밋 `debc9fd747bb2123160a98046ad1c2d4da44a567`을 기준으로 가져왔으며, 학회 당시 사용했던 정확한 버전과 동일한지는 확인되지 않았다. 원본 전체 실행 및 학습은 이번 업로드에서 수행하지 않았다. 스터디 자료와 분석 기록은 개인 학습 활동이며 원본 코드의 저작권은 원 저작자에게 있다.

## 면접 및 코드 학습 순서

1. `attention`에서 Q/K의 내적과 scaling, softmax 후 V의 가중합을 추적한다.
2. `MultiHeadedAttention`에서 `[batch, length, d_model]`이 여러 head로 분할된 뒤 결합되는 과정을 확인한다.
3. `subsequent_mask`에서 decoder의 미래 토큰 제한이 학습 시 정보 누출을 막는 이유를 설명한다.
4. `EncoderLayer`와 `DecoderLayer`를 비교하여 self-attention과 cross-attention의 입력 차이를 확인한다.

이 항목은 복습용 코드 읽기 안내이며 추가로 수행한 자체 모델 학습이나 실험 결과는 아니다.
