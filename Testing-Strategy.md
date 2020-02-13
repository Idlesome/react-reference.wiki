# Strategy

The value to you in testing is confidence. When writing a test, you should be able to ask yourself "what confidence/stability am I gaining from this?" and have a reasonable answer.

## Unit tests:

✅ Cost less time to build and maintain

✅ Easier to debug

X Provide lower levels of confidence as they are disconnected from the application and further away from realistic use of the component

## Integration tests:

✅ Are as close to manual testing without being an E2E test, therefor highly realistic/accurate, should give high levels of confidence

X Take much more time to build and maintain and are harder to debug

Excellent reference for testing strategy: https://kentcdodds.com/blog/unit-vs-integration-vs-e2e-tests

## Reference

### Debug/select the second occurrence of a class
```
screen.debug(container.querySelectorAll(".filter-button")[1]);
```