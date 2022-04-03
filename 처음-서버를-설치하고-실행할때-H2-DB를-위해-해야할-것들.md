아래 모든 파일은 film-domain 내부에 있습니다.

# 1. application-prod.yaml

application-prod.yaml 을 보면 db가 재생성 되지 않도록 아래처럼 되어있다.

```yaml
spring.sql.init.mode : never 
```

처음에 파일을 생성해야하므로 never 대신 always로 하여 실행한다.

# 2. schema-dev.sql

처음 생성할때 이미 설정되어있는 잔재 혹은 안전하게 생성하기 위해 아래 내용을 맨 위에 추가합니다.

```sql
DROP TABLE IF EXISTS group_permission CASCADE;
DROP TABLE IF EXISTS groups CASCADE;
DROP TABLE IF EXISTS permissions CASCADE;
DROP TABLE IF EXISTS users CASCADE;
DROP TABLE IF EXISTS auths CASCADE;
DROP TABLE IF EXISTS `posts`;
DROP TABLE IF EXISTS `post_images`;
DROP TABLE IF EXISTS `post_details`;
DROP TABLE IF EXISTS `post_states`;
DROP TABLE IF EXISTS `post_authorities`;

```

schema-local.sql을 참고하면 된다.