# 1. 문제 제기

- Quality 평가에 사용했던 데이터셋으로 Aesthetic Score를 측정했더니 어느정도 의미있는 분포가 나오기는 했음
    
    ![aesthetic_score_distribution](https://github.com/user-attachments/assets/0fffbbe3-b718-47d4-af5c-0917664554fc)

    Sharp(초록색)이 고품질. defocused, motion blurred는 저품질
    
- 그러나 Aesthetic Score를 매기는 이유가 ‘하이라이트 사진’ 추천이라면, 단순히 Aesthetic Score만 사용하기보다 Quality 평가에 사용했던 점수도 같이 반영하면 더 의미있는 결과가 나오지 않을까 생각