## 🪄 Analyzer 커스텀하기

Analyzer는 char_filter, tokenizer, filter 로 구성되어있다.  
이들은 각각  
- Character Filter : 텍스트 전처리 단계에서 동작하는 필터  
- Tokenizer : 텍스트를 단어 단위로 쪼개는 역할  
- Token Filter : 토크나이저가 만든 토큰을 변형, 정규화, 필터링
역할을 한다. 

analyzer의 기본 구성을 standard라고 하는데 
standard의 값은 다음과 같다.
```bash
{
   "char_filter":[],
   "tokenizer": "standard",
   "filter":["lowercase"]
}
```
이렇게 직접 정의해도 되고 그냥 `standard`를 입력해도 된다.  


## 최소한의 기능 Analyzer

먼저 products 인덱스를 만든다.

PUT /products