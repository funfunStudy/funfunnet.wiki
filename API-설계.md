# 기본
* 기본 Uri는 {servicename}/{version}/{REST URL} 의 형식을 갖는다.

## Article
| resources            | GET              | POST       | PUT          | DELETE    |
| -------------------- |------------------| ----------:| ------------|----------|
| articles             | 글 전체 가져오기     | ~~글 등록~~ | ~~글 업데이트(벌크)~~ | ~~전체 글 삭제~~  |
| articles/{articleId} | ~~id의 글 가져오기~~ | ~~Erro~~  | ~~글 업데이트~~     | ~~id의 글 삭제~~ |

## TAG
| resources            | GET            | POST       | PUT            | DELETE    |
| -------------------- |----------------| ----------:| ---------------|----------|
| tags                 | tag목록 가져오기  | ~~tag 등록~~     | ~~tag 업데이트(벌크)~~|~~전체 tag 삭제~~  |
| tags/{tagId}         | ~~id의 tag 가져오기~~ |   ~~Erro~~     | ~~tag 업데이트~~     | ~~id의 tag 삭제~~ |

## 검색
| resources            | GET |
| ---------------------| ----|
|/articles?q={word}    | word가 들어 있는 article 검색 |
|/articles?q={word}&offset=20&limit=10    | word가 들어 있는 article 검색 (20 번째 index부터 10개) |
|/articles?tag={tag}   | tag가 들어 있는 article 검색 |
|/articles?tag={tag}&offset=20&limit=10   | tag가 들어 있는 article 검색 (20 번째 index부터 10개) |

## 기타
1.0에는 위의 api 만 구현 할 예정이며 추후에 필요하다면 추가로 개발 할 예정.