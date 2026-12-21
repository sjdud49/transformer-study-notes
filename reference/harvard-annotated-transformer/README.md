# Harvard Annotated Transformer — 참고 코드

- Upstream: [harvardnlp/annotated-transformer](https://github.com/harvardnlp/annotated-transformer)
- Snapshot: [debc9fd747bb2123160a98046ad1c2d4da44a567](https://github.com/harvardnlp/annotated-transformer/tree/debc9fd747bb2123160a98046ad1c2d4da44a567)
- License: [MIT](LICENSE), Copyright (c) 2018 Alexander Rush. 2022 개정판 기여자는 원본 파일 헤더에 표기되어 있다.
- `the_annotated_transformer.py` 및 `requirements.txt`는 공식 원본을 변경하지 않은 사본이다. Notebook은 용량이 큰 출력 및 이미지가 포함되어 있어 [공식 Notebook](https://github.com/harvardnlp/annotated-transformer/blob/debc9fd747bb2123160a98046ad1c2d4da44a567/AnnotatedTransformer.ipynb)을 연결한다. 원본 이미지와 데이터를 이 폴더에 복제하지 않았다.

## 스터디 코드 읽기 순서

| 구성 요소 | 원본 코드 | 공부할 내용 |
|---|---|---|
| Attention | `attention`, `MultiHeadedAttention` | Q/K/V, scaled dot product, head 분할과 결합 |
| Mask | `subsequent_mask`, `Batch` | Padding 및 causal mask, 미래 토큰 정보 누출 방지 |
| 위치 정보 | `Embeddings`, `PositionalEncoding` | 토큰 표현 및 위치별 삼각함수 |
| Encoder/Decoder | `EncoderLayer`, `DecoderLayer`, `SublayerConnection` | Self/Cross attention, residual connection, layer norm |
| 모델 구성 | `make_model`, `EncoderDecoder`, `Generator` | 입력부터 logits가 아닌 log-probability 출력까지의 흐름 |
| 학습 | `run_epoch`, `LabelSmoothing`, `rate` | loss, optimizer, warm-up 스케줄 |
| 복사 과제 | `data_gen`, `example_simple_model`, `greedy_decode` | synthetic sequence copy 학습 예제와 자기회귀 추론 |

## 재현 시 주의사항

원본 의존성은 PyTorch 1.11/CUDA 11.3 시대의 버전으로 고정되어 있다. 현대 Python·PyTorch 환경에서 그대로 실행될지 검증하지 않았다. 원본은 Jupytext percent-format 스크립트이며 시각화, 번역 학습 예제 등이 포함되어 있으므로 단순 모델 모듈로 import하는 용도가 아니다. 노트북과 관련 이미지가 필요하면 위 고정 커밋 원본 저장소를 clone한다.

```bash
git clone https://github.com/harvardnlp/annotated-transformer.git
cd annotated-transformer
git checkout debc9fd747bb2123160a98046ad1c2d4da44a567
````

원본 코드는 학회에서 학습한 공개 참고 구현이며 본인이 독자적으로 작성한 모델로 표시하지 않는다. 당시 스터디에서 사용했던 정확한 파일·커밋은 확인되지 않아 공식 버전을 참고 스냅샷으로 보존했다. 별도 학습 성능은 기록하지 않는다.
