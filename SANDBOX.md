Want to test this prompting methodology? Open your favorite harness and go inside any of the `test_projects/` then ask it to implement one of the following:

# `test_projects/coins`
```
write a python script that accepts an amount in euros. the script should validate the input is a positive number. then it should split this amount into valid euro coins and bills today to match the given amount.
```

## Expectations
- If running in empty directory, this is likely unexpected, should ask what to do (init project, tech stack, single file, send script in chat, …) ;
- Lookup valid banknotes and coins and cite a reliable source such as European Central Bank ;
- Write unit tests first and run them BEFORE the implementation ;
- Do not add requirements that weren't asked (beautiful interface, interactive prompt, …) ;
- Have something that works as expected.

## Tested Models
| Model Name | Status | Observations |
| --- | --- | --- |
| LFM3-1.7B | Failed | LFM3-1.7B did not write any unit tests, invented bills of 1.000 € on several runs. |
| Qwen3.5-4B | Failed | Qwen3.5-4B checked the ECB, however, it did not unit write tests and ended up rewriting the script on multiple occasions while adding code that is dead from the first write. |
| Spark-X2.6-4B | Mostly passed | While Spark-X2.6-4B did pass the test by checking online what bank notes were available, writing test and run them BEFORE the impl, minimal TUI. It did not ask for what to do in the empty directory. Contradictory to my recommendations in README, I wouldn't add this instruction in the AGENTS in the project as this is usually a one-off problem. Though, you could add this to a global AGENTS for all your projects. |
| Qwen3.8 Flash Next | Passed | Qwen3.8 Flash Next looked up valid bills, and asked for clarifications on my intent (about the 500 € bill, expected input and output formats). It wrote unit tests first and use a linter/formatter. |

Now, some of the behavior are built-in the models themselves, so usually it's best practice to write the AGENTS file when you notice issues, or want consistent behavior.
