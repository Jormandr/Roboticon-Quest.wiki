Tests are written in JUnit

# Local Testing

## Gradle

Navigate to the repo root and run `./gradlew check`

## Eclipse

This requires some configuration as Eclipse by default runs the tests with the wrong working directory. Configure the `test` project to use the same directory as described in the main project setup document, then use `Run -> Run As -> JUnit Test`

# 'Cloud' Testing/Continuous Integration

## Travis

If you make an account on Travis CI, you can theoretically just add this repo and it will 'just work'. See their documents for Slack integration etc.
