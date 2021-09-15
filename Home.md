Welcome to the study wiki!

## 01.Intellij 와 MySql설치 - 스프링 부트 프로젝트 (어드민 페이지 만들기)

2:11
윈도우
인텔리제이 커뮤니티 버전으로 충분히 활용 가능
학생의 경우 저렴하게 구매 가능


15:08
Spring Boot version : 현재 최신버전은 2.5.0, 이대로 사용해도 무방하나 버전에 따른 차이가 발생할 수도 있음.

## 04.POST - 스프링 부트 프로젝트 (어드민 페이지 만들기)

6:49
restlet client : https://chrome.google.com/webstore/detail/talend-api-tester-free-ed/aejoelaoggembcahagimdiliamlcdmfm?hl=ko

## 06.Lombok - 스프링 부트 프로젝트 (어드민 페이지 만들기)

5:30
lombok 디펜던시
```
compileOnly 'org.projectlombok:lombok'
annotationProcessor 'org.projectlombok:lombok'
```

## 07.JPA - 스프링 부트 프로젝트 (어드민 페이지 만들기)

6:05
JPA Dependencies
```
implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
runtimeOnly 'mysql:mysql-connector-java'
```

## 08.Entity 생성과 Repository - 스프링 부트 프로젝트 (어드민 페이지 만들기)

9:21
JPA Entity 는 빈 생성자가 있어야 함
https://goodyhlee.wordpress.com/2016/06/20/177/
```
@NoArgsConstructor
  public class User {
```

## 09.JPA를 통한 CRUD 배우기 - 1_1 - 스프링 부트 프로젝트 (어드민 페이지 만들기)

1:41
상속을 받기 위해서는 클래스 접근제한자가 public 이어야 한다.
StudyApplicationTests 클래스 기본은 설정되어있지 않기에 protected 로 되어있고 public 으로 변경이 필요

## 11.JPA를 통한 CRUD 배우기 - 2 - 스프링 부트 프로젝트 (어드민 페이지 만들기)

6:12
@test 어노테이션 사용시 import org.junit.Test; 가 안된다면
Project Structure 에 Libraries 에서 junit:junut:4.13.1 을 추가해주고 import 를 시켜준다.

## 13.JPA 연관관계 설정 배우기 - 코딩하기 - 1 - 스프링 부트 프로젝트 (어드민 페이지 만들기)

13:18
12장에서 진행한 전체 sql 문을 돌리면 테이블과 entity 가 강의의 시점과 달라서 오류가 계속 발생..
테이블은 그대로 두고 오류에 해당하는 필드를 entity 에 셋팅해주는 형식으로 해결 (필수필드는 아무값이나 넣어서 테스트 통과)

## 26.JPA의 추가기능 - 스프링 부트 프로젝트 (어드민 페이지 만들기)

2:18
상속 이 아니라 구현
6:01
테스트에서 createdAt 이 설정이 안되는 경우
AdminUserRepositoryTest 에 어노테이션이 필요
@EnableJpaAuditing 또는 @import(JpaConfig.class)
범용적으로 적용하기 위해 모든 테스트클래스가 상속받은 StudyApplicationTests 에 적용
https://stackoverflow.com/questions/51709727/spring-boot-jpacreateddate-lastmodifieddate-not-being-populated-when-saving-th/51710770

## 10-01. 샘플 데이터 생성하기 - 스프링 부트 프로젝트 (어드민 페이지 만들기)

7:20
아래 오류 발생시
```
src\test\java\com\example\study\sample\PartnerSample.java:54: error: cannot find symbol
log.info("{}",partner);
^
symbol: variable log
location: class com.example.study.sample.PartnerSample
```
build.gradle 에 추가 필요
```
testCompileOnly 'org.projectlombok:lombok:1.18.18'
testAnnotationProcessor 'org.projectlombok:lombok:1.18.18'
```

## 10-01. 샘플 데이터 생성하기 - 스프링 부트 프로젝트 (어드민 페이지 만들기)

7:23
첨부파일 넣고 테스트 실행했을때 오류발생
https://stackoverflow.com/questions/55405441/intelij-2019-1-update-breaks-junit-tests
RUN TEST USING 을 INTELLIJ 로 수정

## 11-02. 페이징 처리 -2 - 스프링 부트 프로젝트 (어드민 페이지 만들기)

15:18

강의 순서대로 하면 앞에서 추상화를 시켰기 때문에 userApiLogicService 를 별도로 선언이 필요
UserApiController 에
```
@Autowired
private UserApiLogicService userApiLogicService;
```
UserApiLogicService 에
```
@Autowired
private UserRepository userRepository;
```