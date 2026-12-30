# Ostorlab Github Action

![Ostorlab ci_can for GithubAction](https://i.ibb.co/XF3cwWw/image.png)

Ostorlab scans mobile applications (Android APK, AAB, iOS IPA), web APIs and web applications, and source code repositories for security and privacy issues. It provides full
coverage by detecting issues on both the client-side and service-side, covering both the application code and
all of its dependencies.

Ostorlab supports all major frameworks, both native and multi-platform. This includes Java, Kotlin, Objective C,
Swift, Flutter, Cordova, React Native, Ionic and Xamarin.

Ostorlab provides both static and dynamic analysis capabilities, detecting over 500 vulnerability classes, like
hardcoded secrets, privacy data leakage, untrusted input inject, outdated dependencies with a database of over 120k
known vulnerable dependency.

## Getting Started

To use Ostorlab Github Action, the first step is to generate an API key. To do so, simply follow the following steps:

1. Go to the [API keys menu](https://report.ostorlab.co/library/api/)
2. Click the new button to generate a new key
3. Copy the api key (You can add a name and an expiry date to your key)
4. Click the save button to save your key
   (You can add a name and an expiry date to your key), do not forget to click the save button to save your key.

![api key](https://github.com/jenkinsci/ostorlab-plugin/raw/master/images/jenkins-apikey.png)

Once you have generated your API, add it to GitHub Secrets. Make sure the name matches the secrets.<name> in the YAML
file. You follow these steps for more detailed
instructions [Github:Creating encrypted secrets for a repository](https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository)

The next steps is to a update your workflow to add an Ostorlab step to trigger the scan. Below is a sample performing
a rapid scan on an Android APK and failing the pipeline on vulnerabilities with `HIGH` severity.

```yaml
on: [push]
jobs:
  ostorlab_test:
    runs-on: ubuntu-latest
    name: Test ostorlab ci actions.
    steps:
      - uses: actions/checkout@v2
      - name: build ostorlab.apk
        run: mv InsecureBankv2.apk ostorlab.apk
      - name: Launch Ostorlab scan
        id: start_scan
        uses: Ostorlab/ostorlab_actions@v1.1.1
        with:
          scan_profile: fast_scan # Specify which scan profile to use for the scan (check scan section).
          asset_type: android-apk # type of asset to scan.
          target: ostorlab.apk # path for target tto scan.
          scan_title: title_scan_ci # type a title for your scan.
          ostorlab_api_key: ${{ secrets.ostorlab_api_key }} # your secret api key.
          break_on_risk_rating: HIGH # Wait for the scan results and force the action to fail if the scan risk is higher
          max_wait_minutes: 30
      - name: Get scan id
        run: echo "Scan Created with id ${{ steps.start_scan.outputs.scan_id }} you can access the full report at https://report.ostorlab.co/scan/${{ steps.start_scan.outputs.scan_id }}/"

```

### Scanning Web Applications

Ostorlab also supports scanning web applications. You can specify a single web application or multiple web applications to scan. Below is an example of scanning multiple web applications:

```yaml
on: [push]
jobs:
  ostorlab_web_scan:
    runs-on: ubuntu-latest
    name: Test ostorlab web scan.
    steps:
      - uses: actions/checkout@v2
      - name: Launch Ostorlab web scan
        id: start_scan
        uses: Ostorlab/ostorlab_actions@v1.1.1
        with:
          scan_profile: full_web_scan
          asset_type: link
          target: --url https://target1.co --url https://target2.ostorlab.co --url https://target3.ostorlab.co --url https://target4.ostorlab.co
          scan_title: web_scan_ci
          ostorlab_api_key: ${{ secrets.ostorlab_api_key }}
          break_on_risk_rating: HIGH
          max_wait_minutes: 60
      - name: Get scan id
        run: echo "Scan Created with id ${{ steps.start_scan.outputs.scan_id }} you can access the full report at https://report.ostorlab.co/scan/${{ steps.start_scan.outputs.scan_id }}/"
```

When scanning web applications, make sure to:
- Use `scan_profile: full_web_scan` for comprehensive web scanning
- Set `asset_type: link` to indicate you're scanning web applications
- In the `target` field, list all URLs you want to scan using the `--url` flag before each URL
- For example: `target: --url https://target1.co --url https://target2.ostorlab.co --url https://target3.ostorlab.co --url https://target4.ostorlab.co`

This configuration allows you to scan multiple web applications in a single job, making it efficient to test related web services together.

### Scanning Source Code Repositories

To scan the current repository, set `asset_type: repository` and omit `target`. The action runs static application
security testing (SAST), software composition analysis (SCA) and secret detection on the commit. On `pull_request`
events that is the pull request head commit; on other events, such as `push`, it is `github.sha`. Ostorlab fetches the
code itself, so the workflow needs no checkout.

**Requirement:** the repository must be connected to the source code integration of your Ostorlab organisation, see
[Configure a Source Code Integration](https://docs.ostorlab.co/tutorials/source_code_scan.html). Otherwise the job fails
with exit code 2 before any scan is created:
`Expected one repository named <owner/name> in the source code integrations of the organisation, found 0.`

```yaml
on: [push, pull_request]
jobs:
  ostorlab_source_code_scan:
    runs-on: ubuntu-latest
    name: Test ostorlab source code scan.
    steps:
      - name: Launch Ostorlab source code scan
        id: start_scan
        uses: Ostorlab/ostorlab_actions@v2.2.0
        with:
          scan_profile: source_code_fast_scan
          asset_type: repository
          scan_title: source_code_scan_ci
          ostorlab_api_key: ${{ secrets.ostorlab_api_key }}
          break_on_risk_rating: HIGH
          max_wait_minutes: 60
      - name: Get scan id
        run: echo "Scan Created with id ${{ steps.start_scan.outputs.scan_id }} you can access the full report at https://report.ostorlab.co/scan/${{ steps.start_scan.outputs.scan_id }}/"
```

Pull requests from forks are not scanned: GitHub does not pass repository secrets, such as `ostorlab_api_key`, to
workflows triggered by pull requests from forks.

Repository scanning requires `v2.2.0` or later of this action; older tags, such as `v1.1.1`, do not support
`asset_type: repository`.

#### Excluding or including files

To list the files that should not be processed, use `excluded_files`, with one path or glob pattern per line, from the
root of the repository:

```yaml
with:
  scan_profile: source_code_fast_scan
  asset_type: repository
  ostorlab_api_key: ${{ secrets.ostorlab_api_key }}
  excluded_files: |
    tests/**
    **/generated.py
    src/legacy/app.py
```

`*` matches inside one folder and `**` matches across folders. Paths start from the root of the repository: `app.py` only
matches the file at the root, and `**/app.py` matches it in any folder.

To exclude a whole folder, write `tests/**`. With a path ending with a slash, such as `tests/`, Ostorlab does not create
the scan and the job fails with exit code 2:
`invalid file path(s) tests/: folders are not supported, use a pattern such as src/** for the files of a folder`.

To scan only specific files, use `included_files` in the same one-path-or-glob-per-line format:

```yaml
with:
  scan_profile: source_code_fast_scan
  asset_type: repository
  ostorlab_api_key: ${{ secrets.ostorlab_api_key }}
  included_files: |
    src/payments/**
    src/checkout/app.py
```

Set only one of the two inputs. When both are set, the job fails with exit code 2 before any scan is created:
`Choose either --excluded-file or --included-file, not both.`

### Sbom/Lock Files

You can supply your SBOM/Lock files to enhance the scan analysis, to do so use the `extra` 
input to pass `--sbom***`, for example to add package-lock.json file use the following example:

```yaml
extra:  --sbom package-lock.json
```
Here you can see the list of the supported files:

- buildscript-gradle.lockfile
- Cargo.lock,
- composer.lock,
- conan.lock,
- Gemfile.lock,
- go.mod,
- gradle.lockfile,
- mix.lock,
- Pipfile.lock,
- package-lock.json,
- packages.lock.json,
- pnpm-lock.yaml,
- poetry.lock,
- pom.xml,
- pubspec.lock,
- requirements.txt,
- yarn.lock,


### Test Credentials

Ostorlab supports performing authenticated testing with either simple login password or custom inputs identified with
name/label and passing value.

To pass test credentials, since the Github YAML Action do not support passing complex objects, you can use the `extra`
input to pass `--test-credetials-***`. For instance to add login/password and a custom credentials with custom names
and values, add the following input:

```yaml
extra: --test-credentials-login test_login --test-credentials-password test_pass --test-credentials-role ci_role --test-credentials-name foo1 --test-credentials-value bar1 --test-credentials-name foo2 --test-credentials-value bar2
```

### Action inputs

The Github actions the following options:

- **`scan_profile`** *(['fast_scan', 'full_scan', 'full_web_scan', 'source_code_fast_scan'])*: [Required] - Specifies the scan profile ( `fast_scan` for fast
  static only analysis, `full_scan` for full static, dynamic and backend coverage, `full_web_scan` for web application scanning,
  and `source_code_fast_scan` for a fast static pass running SAST, SCA and secret detection on a source code repository).
- **`asset_type`** *(['android-apk', 'android-aab', 'ios-ipa', 'link', 'repository'])*: [Required] - Target asset, Ostorlab supports APK, AAB,
  IPA, web applications (link) and source code repositories (repository). For web applications, use `link`.
- **`target`**: [Required except for `repository`] - For mobile applications: path to the file to scan. For web applications: list of URLs to scan using the format `--url https://example1.com --url https://example2.com`.
  For `repository`, omit it: the repository and commit are derived from the workflow context.
- **`ostorlab_api_key`**: [Required] - API Key from Ostorlab portal.
- **`scan_title`**: [Optional] - A scan title to identify your scan.
- **`break_on_risk_rating`** *(['HIGH', 'MEDIUM', 'LOW','POTENTIALLY])*: [Optional] - Wait for the scan results and
  force the action to fail if the risk rating is higher than the provided value.
- **`max_wait_minutes`**: [Optional] - Max wait time in minutes, pipeline will not fail if the scan times out.
- **`extra`**: [Optional] - Extra argument flags to pass to the Ostorlab ci-scan CLI. Common use case is passing the scan
  test credentials.
- **`excluded_files`**: [Optional] - Only for `repository`. Files that should not be processed, one path or glob pattern
  per line, from the root of the repository.
- **`included_files`**: [Optional] - Only for `repository`. The only files that should be processed, one path or glob
  pattern per line, from the root of the repository. Cannot be used with `excluded_files`.

### Action outputs

- **`scan_id`** - The scan id is accessible using the following syntax ${{ steps.STEP_ID.outputs.scan_id }}.

### More details

- [ostorlab.co](https://www.ostorlab.co/)
- [Risk Ratings](https://docs.ostorlab.co/guide/#risk-ratings)
- [Ostorlab SDK](https://github.com/ostorlab/ostorlab)
