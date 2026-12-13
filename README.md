# small.co.kr 안내 페이지

양도세 계산 앱 서버가 준비될 때까지 GitHub Pages로 **small.co.kr**에 "준비 중" 페이지를 보여줍니다.
small.kr(Vet Apps)로 넘기지 않습니다.

- `CNAME`: small.co.kr
- `index.html`, `404.html`: 같은 안내 페이지

서버를 연결할 때는 DNS의 A 레코드를 새 서버로 바꾸고 이 저장소의 Pages를 끕니다.

## DNS (아이네임즈 네임서비스, small.co.kr)
| 종류 | 호스트 | 값 |
|---|---|---|
| A | small.co.kr | 185.199.108.153 |
| A | small.co.kr | 185.199.109.153 |
| A | small.co.kr | 185.199.110.153 |
| A | small.co.kr | 185.199.111.153 |
| CNAME | www.small.co.kr | jinseo4u.github.io |
