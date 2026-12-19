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
