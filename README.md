# Ethical-Hacking_Task-6
Just a internship Task.
# Password Strength Evaluation

## Objective
Understand what makes a password strong and test it against password strength tools.

## Tools Used
- [PasswordMeter](https://passwordmeter.com/)
- [zxcvbn estimator](https://zxcvbn-ts.github.io/zxcvbn/guide/)

## Steps Followed
1. Created multiple sample passwords with varying complexity.
2. Tested each password on online strength checkers.
3. Noted scores and feedback from tools.
4. Identified best practices for creating strong passwords.
5. Researched common password attacks (brute force, dictionary, credential stuffing, rainbow tables).
6. Summarized how password complexity affects security.

## Results Summary
| Password             | Score (PasswordMeter) | Strength (zxcvbn) | Feedback                                   |
|----------------------|-----------------------|-------------------|-------------------------------------------|
| 123456              | 5% (Very Weak)        | Very Weak         | Too short, only digits, common password    |
| Pass1234            | 40% (Weak/Medium)     | Weak              | Predictable pattern, lacks symbols         |
| Sunshine2025        | 55% (Medium)          | Fair              | Common word + numbers, better length       |
| G!t@r#R0ckz2025     | 90% (Strong)          | Strong            | Good mix of cases, numbers, symbols, long  |
| My$ecureP@ssw0rd!   | 95% (Very Strong)     | Very Strong       | Randomized, long, hard to guess            |

## Key Tips Learned
- Use at least 12–16 characters.
- Mix uppercase, lowercase, numbers, and symbols.
- Avoid dictionary words and common patterns.
- Passphrases are both strong and easier to remember.
- Never reuse passwords across accounts.

## Conclusion
Complexity and length directly improve resistance against brute force and dictionary attacks. Strong, unique passwords are essential for protecting accounts and systems.
