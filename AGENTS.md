## 1. Writing Tests
Always write appropriate test code after completing your work, or modify existing tests to ensure they work correctly.
All test cases must follow the Given-When-Then structure for clarity and consistency.
```Java
// Given
Member member = new Member("user@example.com", "User");
memberRepository.save(member);

// When
MemberResponse response = memberService.findByEmail("user@example.com");

// Then
assertThat(response.getEmail()).isEqualTo("user@example.com");
```

## 2. Tests as Documentation
Tests should act as practical documentation of your code. Write tests as if you are explaining your implementation to other developers. They must clearly demonstrate how the code is intended to be used, provide practical validation of its behavior, and serve as a reliable reference during refactoring.

## 3. Clean Code and Design Patterns
Always consider clean code principles and design patterns when writing code. However, prioritize practicality: if strict adherence to clean code or patterns reduces usability or efficiency, be ready to adapt. The ultimate goal is to consistently deliver high-quality, maintainable, and pragmatic code.