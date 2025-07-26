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


# ✅ springframework.validation
```java
@Service
@Transactional
@Validated
@RequiredArgsConstructor
public class MemberService implements MemberRegister {
    private final MemberRepository memberRepository;
    private final EmailSender emailSender;
    private final PasswordEncoder passwordEncoder;

    @Override
    public Member register(@Valid MemberRegisterRequest registerRequest) {
    }
}
```

```java
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.Size;

public record MemberRegisterRequest(
        @Email String email,
        @Size(min = 5, max = 20) String nickname,
        @Size(min = 8, max = 100) String password) {
}

```


# ✅ junit-platform.properties
```
spring.test.constructor.autowire.mode=all

```
