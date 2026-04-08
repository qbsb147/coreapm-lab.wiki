# 🪄 Analyzer 커스텀하기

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

```bash
PUT /products
```

그리고 다음과 같이 상품의 이름의 매핑을 정의한다.
```bash
PUT /products/_mapping
{
    "properties":{
        "name":{
            "type":"text"
        }
    }
}
```

이제 데이터를 입력하고 

```bash
POST /products/_doc
{
    "name": "Apple 2025 맥북 에어 13 M4 10코어"
}
```
테스트를 해보자
```bash
GET /products/_search
{
    "query": { "match": { "name": "10코어" }}
}
```

```bash
    "hits": [
      {
        "_index": "products",
        "_id": "OBggbp0BZ__Q20OqxXIJ",
        "_score": 0.2876821,
        "_source": {
          "name": "Apple 2025 맥북 에어 13 M4 10코어"
        }
      }
    ]
```
아무래도 한 단어가 매칭됐기 때문에 score가 좀 낮게 나왔지만 어쨌든 검색된 걸 확인할 수 있었다.
이는 단어가 standard tokenizer로 분리돼서 공백, 구두점 및 특수문자, 문장부호 포함 접두/접미 처리, 유니코드 문자 처리 기준으로 분리되어 분리된 단어를 가지고 검색하는 것이다.

근데 이는 filter에 lowercase가 없어서 넣어진 데이터가 Apple인 이 상황에서 apple이라고 검색하면 이 문서는 검색되지 않는다. 이를 해결하기 위해 filter에 lowercase를 적용시켜보자

## Filter에 lowercase 적용

```bash
PUT /boards
{
  "settings": {
    "analysis": {
      "analyzer": {
        "boards_content_analyzer":{
          "char_filter":["html_strip"],
          "tokenizer":"standard",
          "filter":["lowercase"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "content": {"type":"text", "analyzer":"boards_content_analyzer"}
    }
  }
}
```

이렇게 인덱스를 생성하고 나서 아까처럼 데이터를 넣으면
```bash
POST /products/_doc
{
    "name": "Apple 2025 맥북 에어 13 M4 10코어"
}
```

apple이라고 검색해도 결과가 잘 나오는 것을 확인할 수 있다.

## HTML 태그 제거 Analyzer

먼저 analyzer를 생성해보자

```bash
PUT /boards
{
  "settings": {
    "analysis": {
      "analyzer": {
        "boards_content_analyzer":{
          "char_filter":["html_strip"],
          "tokenizer":"standard",
          "filter":["lowercase"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "content": {"type":"text", "analyzer":"boards_content_analyzer"}
    }
  }
}
```

그리고 데이터를 입력해보고 h1으로 검색 테스트를 해본다.
```bash
POST /boards/_doc
{
  "content":"<h1>Running cats, jumping quickly - over the lazy dogs!</h1>"
}
GET /boards/_search
{
  "query": {"match": {"content":"h1"}}
}
```
```bash
    "max_score": 0.39556286,
    "hits": [
      {
        "_index": "boards",
        "_id": "ORgrbp0BZ__Q20OqHnIA",
        "_score": 0.39556286,
        "_source": {
          "content": "<h1>Running cats, jumping quickly - over the lazy dogs!</h1>"
        }
      }
    ]
```
결과를 보면 예상대로 charactor_filter를 적용 안 했기 때문에 html 태그를 입력해도 결과가 나오는 것을 확인할 수 있다.  

그럼 이제 html_strip를 char_filter에 넣어서 태그 제거용 analyzer를 생성해보자  
- HTML 태그 제거용 analyzer 생성:
```bash
PUT /boards
{
  "settings": {
    "analysis": {
      "analyzer": {
        "boards_content_analyzer":{
          "char_filter":["html_strip"],
          "tokenizer":"standard",
          "filter":["lowercase"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "content": {"type":"text", "analyzer":"boards_content_analyzer"}
    }
  }
}
```

이제 데이터를 입력 후 검색 테스트를 해보면
```bash
POST /boards/_doc
{
  "content":"<h1>Running cats, jumping quickly - over the lazy dogs!</h1>"
}
GET /boards/_search
{
  "query": {"match": {"content":"h1"}}
}
```

```bash
  "hits": {
    "total": {
      "value": 0,
      "relation": "eq"
    },
    "max_score": null,
    "hits": []
  }
```
html 태그가 지워져서 결과가 나오지 않는 것을 확인할 수 있다.

그럼 실제로 html가 지워진 내용을 확인해보기 위해 다음 쿼리를 실행해보자

```bash
GET /boards/_analyze
{
    "field": "content",
    "text":"<h1>Running cats, jumping quickly - over the lazy dogs!</h1>"
}
```
를 실행시켜서 내용을 확인해보면 

```bash
{
  "tokens": [
    {
      "token": "running",
      "start_offset": 4,
      "end_offset": 11,
      "type": "<ALPHANUM>",
      "position": 0
    },
    {
      "token": "cats",
      "start_offset": 12,
      "end_offset": 16,
      "type": "<ALPHANUM>",
      "position": 1
    },
    {
      "token": "jumping",
      "start_offset": 18,
      "end_offset": 25,
      "type": "<ALPHANUM>",
      "position": 2
    },
    {
      "token": "quickly",
      "start_offset": 26,
      "end_offset": 33,
      "type": "<ALPHANUM>",
      "position": 3
    },
    {
      "token": "over",
      "start_offset": 36,
      "end_offset": 40,
      "type": "<ALPHANUM>",
      "position": 4
    },
    {
      "token": "the",
      "start_offset": 41,
      "end_offset": 44,
      "type": "<ALPHANUM>",
      "position": 5
    },
    {
      "token": "lazy",
      "start_offset": 45,
      "end_offset": 49,
      "type": "<ALPHANUM>",
      "position": 6
    },
    {
      "token": "dogs",
      "start_offset": 50,
      "end_offset": 54,
      "type": "<ALPHANUM>",
      "position": 7
    }
  ]
}
```

html 태그가 사라진 걸 확인할 수 있다.

이제 쿼리문을 어떻게 작성하면 어떤 결과가 나오는 지 예상될 수 있으니 이제부터 좀 더 간결하게 설명해보겠다.

## Stop Filter로 불용어(is, a, the ... ) 제거

영어 불용어나 일반 단어 제거하기 위해서는 filter에 stop를 넣어주면 된다.
```bash
"filter": ["lowercase", "stop"]
```
그러면 `The cat and the dog are friends.` 를 입력했을 때  
`cat`, `dog`, `friends`만 남게 된다.

## Stemmer 사용
이는 단어 형태를 통일해서 검색 가능하게 한다. 적용은 다음과 같이하면 된다.
단어 형태를 통일해서 검색 가능하게:
```bash
"filter": ["lowercase", "stemmer"]
```

이러면
```bash
GET /boards/_analyze
{
    "field":"content",
    "text": "Running cats, jumping!"
}
```
를 실행시킬 때  
run, cat, jump 만 남게 되며 단어 형태를 이처럼 단순화된다.  
마찬가지로 검색하는 것도 이처럼 되어 running를 검색해도 해당 문서를 찾을 수 있게 된다.  

## Synonym Filter 적용

이를 적용하면 동의어 처리를 인위적으로 할 수 있다.  

- 동의어 처리:
```bash
PUT /products
{
    "settings": {
        "analysis": {
            "filter": {
                "products_synonym_filter":{
                    "type": "synonym",
                    "synonyms":[
                        "notebook, 노트북, 랩탑, 휴대용 컴퓨터, laptop",
                        "samsung, 삼성"
                    ]
                }
            },
            "analyzer": {
                "products_name_anaylzer":{
                    "char_filter":[],
                    "tokenizer":"standard",
                    "filter":[
                        "lowercase",
                        "products_synonym_filter"
                    ]
                }
            }
        }
    },
    "mappings": {
        "properties": {
            "name":{
                "type": "text",
                "analyzer": "products_name_anaylzer"
            }
        }
    }
}
```
이렇게하면 [notebook, 노트북, 랩탑, 휴대용 컴퓨터, laptop]는 모두 같은 단어로 [samsung, 삼성]는 서로가 같은 단어로 인식한다.  
그래서 
```bash
POST /products/_doc
{
    "name": "Samsung Notebook"
}
```
를 한 뒤에 
```bash
GET /products/_search
{
    "query": {
        "match": {
          "name": "노트북"
        }
    }
}
```
를 해도 `Samsung Notebook`가 결과값으로 나타나게 된다.

위의 기능들은 기본적으로 동의어를 제외하면 영어에 적용되는 것들이다.  
한글 맞춤 Analyzer를 사용하기 위해서는 해당 Analyzer를 install 해줘야한다.
> 해당 내용은 `docker-compose`에 나와있으니 참고 바란다.

만약 nori를 설치 받았다면 
```bash
GET /_analyze
{
    "text": "백화점에서 쇼핑을 하다가 친구를 만났다.",
    "analyzer":"nori"
}
```
를 했을 때 단어가 변환되고 분리된 것을 확인할 수 있다.

여기서 nori는 다음과 같다
```bash
GET /_analyze
{
    "text": "백화점에서 쇼핑을 하다가 친구를 만났다.",
    "char_filter":[],
    "tokenizer": "nori_tokenizer",
    "filter":["nori_part_of_speech", "nori_readingform", "lowercase"]
}
```
- nori_part_of_speech: 의미 없는 조사 제거, 
- nori_readingform: 한자를 한글로 변환해서 저장

이를 사용하면 한글과 영어 모두 단어를 분리해주지만 [it, on ...]과 같은 불용어가 안 사라지고 여러 영어 형태를 단순화된 형태로 변환하지 못한다.  

따라서 한글 영어 모두가 쓰일 때는 nori에 stop하고 stemmer를 추가해준다. 그럼 불용어가 사라지고 형태도 단순화시킬 수 있다.  
```
GET /_analyze
{
    "text":"오늘 영어 책에서 'It depends on ther results.'이라는 문구를 봤다.",
    "char_filter":[],
    "tokenizer": "nori_tokenizer",
    "filter":["nori_part_of_speech", "nori_readingform", "lowercase", "stop", "stemmer"]
}
```

다음 결과를 보고 글을 마무리하자

```bash
{
  "tokens": [
    {
      "token": "영어",
      "start_offset": 3,
      "end_offset": 5,
      "type": "word",
      "position": 1
    },
    {
      "token": "책",
      "start_offset": 6,
      "end_offset": 7,
      "type": "word",
      "position": 2
    },
    {
      "token": "depend",
      "start_offset": 14,
      "end_offset": 21,
      "type": "word",
      "position": 5
    },
    {
      "token": "ther",
      "start_offset": 25,
      "end_offset": 29,
      "type": "word",
      "position": 7
    },
    {
      "token": "result",
      "start_offset": 30,
      "end_offset": 37,
      "type": "word",
      "position": 8
    },
    {
      "token": "이",
      "start_offset": 39,
      "end_offset": 40,
      "type": "word",
      "position": 9
    },
    {
      "token": "문구",
      "start_offset": 43,
      "end_offset": 45,
      "type": "word",
      "position": 11
    },
    {
      "token": "보",
      "start_offset": 47,
      "end_offset": 48,
      "type": "word",
      "position": 13
    }
  ]
}
```
