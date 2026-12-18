# Contributing

Issues and pull requests are welcome. The project has one maintainer, so an answer can take time.

## Report or propose

Open an issue with one of the [forms](https://github.com/MatteoVincenti/log-service-js/issues/new/choose). Report a vulnerability in private, as [SECURITY.md](SECURITY.md) says. Open an issue before you write a large change. The to-do list in the [README](README.md) shows what is missing.

## Change the code

You need Node.js and Yarn 1.

1. Fork the repository and create a branch from `main`. Contributions reach `main` only through a pull request.
2. Install the packages and make the change:

   ```bash
   yarn install --frozen-lockfile
   ```

3. Build the bundle and commit it with the source. The demo pages load `public/assets/index.esm.js`:

   ```bash
   yarn build
   ```

4. Open the demo with `yarn serve` and check the console and the page. There are no automated tests yet, so say in the pull request what you tried.
5. Add a line under "Unreleased" in [CHANGELOG.md](CHANGELOG.md) if a user will notice the change.
6. Open the pull request against `main` and fill in its template.

Pull requests are merged with a rebase, so every commit stays in the history: keep each one complete and its message clear.

## Where new code goes

- A **strategy** decides when a message is sent. It implements `LogStrategyInterface` and lives in `src/Application/Strategies`.
- A **provider** decides where a message goes. It implements `LogProviderInterface` and lives in `src/Application/Providers`.
- A **formatter** turns a message into text. It implements `FormatterInterface` and lives in `src/Application/Formatters`.

Export it from `src/index.ts`. A strategy must not know its provider's class, and a provider must not decide when to send.

## Commits

Commits follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```text
type(scope): subject
```

- The type is `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`, `ci`, `chore` or `revert`.
- The scope is optional, for example `providers`, `strategies` or `build`.
- The subject is in English and in the imperative.

You can keep your address private with GitHub's [noreply email](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address).
