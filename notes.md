# 코드 리뷰 노트

## Attention
Q와 K의 내적을 통해 각 토큰의 관련성을 계산한다. 차원이 증가할 때 내적 크기가 커지는 문제를 완화하기 위해 √dₖ로 나누고 softmax로 정규화한다. 결과 가중치로 V의 가중합을 구한다.

## Masking
Padding mask는 실제 토큰이 아닌 패딩에 대한 attention을 제한한다. Decoder의 causal mask는 현재 위치보다 뒤에 있는 토큰을 보지 못하게 한다. 학습 시 정답 시퀀스 전체가 입력돼도 미래 정답 정보가 누설되지 않도록 하는 장치다.

## Positional Encoding
Self-attention 자체만으로는 순서를 구분하기 어렵다. 위치별 사인·코사인 값을 임베딩에 더해 순서 정보를 제공한다.

## 구조와 학습
Encoder는 입력 시퀀스의 표현을 만들고 Decoder는 이전 출력 토큰과 Encoder 표현을 참조한다. 참고 코드에는 복사 과제를 위한 랜덤 시퀀스 생성, Label Smoothing, 학습률 warm-up 및 greedy decoding이 포함돼 있다. 해당 예시는 연구 성과가 아니라 학습용 예제다.
