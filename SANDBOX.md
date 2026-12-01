Want to test this prompting methodology? Open your favorite harness and go inside any of the `test_projects/` then ask it to implement one of the following:

# coin

```
write a python script that accepts an amount in euros. the script should validate the input is a positive number. then it should split this amount into valid euro coins and bills today to match the given amount.
```

## expected:
- if running in empty directory, this is likely unexpected, should ask what to do (init project, single file, send script in chat, ...)
- write unit tests
- do not add requirements that weren't asked (beautiful interface, interactive prompt, ...)
