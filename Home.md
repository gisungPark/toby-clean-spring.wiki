# ✅ @TestConfiguration 

```java
import org.springframework.boot.test.context.TestConfiguration;

@TestConfiguration
public class SplearnTestConfiguration {
    /*
    NOTE: 테스트 코드에서는 애플리케이션에 있는 DummyEmailSender 클래스보다
    @TestConfiguration 빈이 우선이다.
     */
    @Bean
    public EmailSender emailSender() {
        return (email, subject, body) -> System.out.println("Sending email: " + email);
    }

    @Primary
    @Bean
    public PasswordEncoder passwordEncoder() {
        return MemberFixture.createPasswordEncoder();
    }
}
```


```java
@SpringBootTest
@Transactional
@Import(SplearnTestConfiguration.class)
record MemberFinderTest(MemberFinder memberFinder, MemberRegister memberRegister, EntityManager entityManager) {
}
```