# cui-test-generator

Java library (Java 25+, parent `de.cuioss:cui-java-parent`) for reproducible random test data in JUnit 5 tests,
published as `de.cuioss.test:cui-test-generator`. Other cuioss repositories consume it through `cuioss-parent-pom`, so
a change of the public API reaches them.

## Build

Use the Maven wrapper. CI builds on Java 25 and 27 (`.github/project.yml`).

- Build: `./mvnw clean install`
- Tests: `./mvnw test`
- One test: `./mvnw test -Dtest=ClassName#methodName`
- Pre-commit: `./mvnw -Ppre-commit clean install` rewrites sources (licence headers and every configured OpenRewrite
  recipe, modernisation included, not only formatting): review the diff and commit it

## Code and tests

- Every generator implements `TypedGenerator<T>`. A new one goes into `impl` (general) or
  `domain` (domain-specific), gets a factory method in `Generators` if it is commonly used and a `GeneratorType` value
  if applicable, and has unit tests.
- Generators draw from the shared `java.util.Random` in `internal.RandomContext`; that is what lets a seed reproduce a
  run.
- Generator tests carry `@EnableGeneratorController`. Test random generation, seed reproducibility, the constraints
  (ranges, patterns) and, where applicable, the collection variants (`Generators.asCollectionGenerator(...)`).
- For parameterized tests prefer `@GeneratorsSource` with a `GeneratorType`; `README.adoc` shows the other sources.

## Git workflow

`main` is protected: never push to it directly. Every change reaches it through a pull request and the merge queue,
which squashes.

1. Create a feature branch, commit and push it.
2. Open the pull request: `gh pr create --repo cuioss/cui-test-generator --base main --title "<title>" --body "<body>"`
3. Wait for CI and the automated reviews: `gh pr checks --watch`
4. Handle every review comment (`gh api --paginate repos/cuioss/cui-test-generator/pulls/<pr-number>/comments`):
   - clearly valid and fixable: fix it, commit, push, reply with what changed and resolve the thread
   - disagreed or out of scope: reply with the reason and resolve the thread
   - not certain: ask the user before acting

   Every comment gets a reply and its thread is resolved.
5. Do not merge or enable auto-merge unless the user explicitly says so; wait for their approval.
6. After the merge: `git checkout main && git pull`

## Releases

Merging a change of `release.current-version` in `.github/project.yml` to `main` publishes a release to Maven Central,
so change that value only as part of a release.
