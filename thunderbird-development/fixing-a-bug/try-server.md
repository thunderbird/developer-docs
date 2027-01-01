# Try Server

The Thunderbird try server works in exactly the same way to the [Firefox try server](https://wiki.mozilla.org/ReleaseEngineering/TryServer) with a few minor differences. The automation is based on the same hardware and tools, so there should be few differences.

{% hint style="info" %}
Thunderbird's Try server is often referred to as "try-comm-central", or "try-cc", but usually it's just known as Try. Use an upper-case T if it makes things clearer.
{% endhint %}

## Getting access to the Try Server

To use the try server, you'll need [Level 1 Commit Access](http://www.mozilla.org/hacking/commit-access-policy/). You can learn more about Mozilla's commit access policies and start the process of signing up for an account here: [Becoming a Mozilla Contributor](http://www.mozilla.org/hacking/committer/).

### Configure your SSH Host

You need to make sure your `~/.ssh/config` is properly configured to use the correct SSH username for the Mozilla Mercurial repository.

Your SSH config file should have something like this:

```bash
Host hg.mozilla.org
  User nemo@thunderbird.net
```

Your **User** should match the SSH username that has been granted [Level 1 Commit Access](http://www.mozilla.org/hacking/commit-access-policy/).

## Adding Try to your Mercurial configuration

This is only required if your pushing to try from Mercurial.

Try server has a separate repository based upon comm-central. You'll need to add the address to your Mercurial configuration file at `path/to/comm-central/.hg/hgrc`:

```
[paths]
default = https://hg.mozilla.org/comm-central
try-cc = ssh://hg.mozilla.org/try-comm-central
```

You can of course [access the repository via HTTP](https://hg.mozilla.org/try-comm-central/), but not push to it, hence the ssh:// address.

{% hint style="info" %}
The name of the comm-central try server must be different from `try`. There's\
an alias in the Mozilla Mercurial configuration that will override this\
configuration if the server is named `try`. The instructions below assume the\
name `try-cc`.
{% endhint %}

## Pushing to Try

Having gained level 1 access and configured Mercurial, you can push to Try. In general, it's just a matter of applying your patch(es), selecting which tasks to run, and pushing to try-comm-central.

### Pushing to Try (New process for Git)

Since moving Thunderbird source code to Git, we now support running `../mach try`, aligning Thunderbird’s try submission workflow with Firefox.

One important difference is that `../mach try` must be run from the `comm` repository when submitting to Thunderbird try, whereas Firefox submissions are made from the `source` repository.

Make sure you have a `mozconfig` file as described in the Thunderbird build instructions, or set the `MOZCONFIG` environment variable to your mozconfig file. The `mach` command needs it to know that your try build should be sent to try-comm-central.

For complete details on using `../mach try`, refer to the Firefox documentation for [Pushing to Try](https://firefox-source-docs.mozilla.org/tools/try/index.html).

While reading the Firefox documentation, note the following Thunderbird-specific differences:

- The GitHub repository for Thunderbird is `https://github.com/thunderbird/thunderbird-desktop`
- The unified Mercurial repository for Thunderbird is `comm-unified`
- The Thunderbird try repository is `https://hg-edge.mozilla.org/try-comm-central`

#### Choosing what tasks to run

You can (and should) control what testing tasks you want to run on your push. Several task selection methods are available, including:
- `../mach try fuzzy` where an interactive interface opens that allows you to select what tasks to run ([see more details](https://firefox-source-docs.mozilla.org/tools/try/selectors/fuzzy.html#understanding-the-interface))
- `../mach try fuzzy --query <query>` where the query selects the tasks rather than opening an interactive interface ([see more details](https://firefox-source-docs.mozilla.org/tools/try/selectors/fuzzy.html#writing-queries))
  - `../mach try fuzzy --and -q "mochitest" -q "windows"` is an example of running all windows mochitest tasks
- `../mach try chooser` is similar to `../mach try fuzzy` except you can choose tasks from a web interface ([see more details](https://firefox-source-docs.mozilla.org/tools/try/selectors/chooser.html))
- `../mach try again` to re-push your last try push or a previous push - ([see more details](https://firefox-source-docs.mozilla.org/tools/try/selectors/again.html))
- `../mach try empty` to push to try but not schedule any additional tasks - ([see more details](https://firefox-source-docs.mozilla.org/tools/try/selectors/empty.html))

### Pushing to Try (Old process for Mercurial)

In general, it's just a matter of applying your patch(es) and running `hg push -r . try-cc` if you're planning to manually trigger tasks from the **Taskcluster** web interface.

For pushes via the command line, we recommend using the `push-to-try` extensions in order to simplify the commands required to automatically trigger jobs and tasks on the try server.

An example of a command to trigger all _mochitest_ jobs for an artifact build will look like this:

{% code overflow="wrap" lineNumbers="true" %}
```bash
hg push-to-try -s ssh://hg.mozilla.org/try-comm-central -m "try: -b o -p all -u mochitest --artifact"
```
{% endcode %}

Read the full list of [try syntax commands](try-server.md#try-syntax) to write in your commit message.

{% hint style="warning" %}
Pushing to try-comm-central will create builds using the **most recent** mozilla-central code, which may or may not be a good idea at the time. Generally it's okay, but there may be unresolved problems between the two repositories. If you strike a problem, ask in the [#maildev Matrix chat room](https://chat.mozilla.org/#/room/#maildev:mozilla.org).\
\
You can also work with a **specific** mozilla-central revision, see "Testing mozilla-central patches" below.
{% endhint %}

#### Choosing what tasks to run

You can (and should) control what testing tasks you want to run on your push. There are several methods to do so:

##### Try syntax

This is the easiest and most common way. A special code (known as Try syntax) is put in the commit message of the tip-most revision being pushed, for example `try: -b o -p linux64 -u all` creates only an "opt" build on 64-bit Linux, and runs all of the tests on that build.

Here is the Try syntax try-comm-central understands:

* `-b` Build type. Use `o` for an opt build (most common), `d` for a debug build, or `do` for both.
* `-p` Platform. There are five platforms. Each also has a `-shippable` variant, which is a complication you probably don't need to think about.
  * `linux` 32-bit Linux
  * `linux64` 64-bit Linux
  * `macosx64` Mac OS (if you don't need a debug build, specify `macosx64-shippable` instead)
  * `win32` 32-bit Windows
  * `win64` 64-bit Windows
  * `all` for all platforms
* `-u` Unit test suites.
  * `mochitest-thunderbird`
  * `xpcshell`
  * `marionette`
  * `all`
* `--artifact` Artifact builds. See the [Artifact Builds page](../building-thunderbird/artifact-builds.md) for more information.

##### Try task configuration

For more control, a special file named `try_task_config.json` and containing a list of the tasks to run is included in one of the pushed revisions.

The contents of the file look like this:

```
{
  "version": 1,
  "use-artifact-builds": true,
  "tasks": [
    "test-linux1804-64-qr/opt-mochitest-thunderbird-e10s-1",
    "test-linux1804-64-qr/opt-mochitest-thunderbird-e10s-2",
    "test-linux1804-64-qr/opt-mochitest-thunderbird-e10s-3",
    "test-linux1804-64-qr/opt-mochitest-thunderbird-e10s-4",
    "test-linux1804-64-qr/opt-mochitest-thunderbird-e10s-5",
    "test-linux1804-64-qr/opt-mochitest-thunderbird-e10s-6",
    "test-linux1804-64-qr/opt-mochitest-thunderbird-e10s-7",
    "test-linux1804-64-qr/opt-xpcshell-e10s-1",
    "test-linux1804-64-qr/opt-xpcshell-e10s-2",
    "test-linux1804-64-qr/opt-xpcshell-e10s-3",
    "test-linux1804-64-qr/opt-xpcshell-e10s-4"
  ]
}
```

`use-artifact-builds` tells the Try server to do an artifact build. Set to false or remove it for a full build. See the [Artifact Builds page](../building-thunderbird/artifact-builds.md) for more information.

`tasks` is a list of tasks to run. In this example it's all of the 64-bit Linux tests. A 64-bit Linux build will also run, because it is required by the tasks specified.

A copy of the file with all available tests is maintained [here](https://github.com/darktrojan/mozconfigs/blob/master/try_task_config.json). A typical workflow would be to copy the file into your working directory, remove the tasks you don't want to run, and commit it. For efficiency you could export the commit as a patch and import it again when needed.

{% hint style="info" %}
Task configurations and names change over time. If you're not getting the tasks you requested, this may be why.
{% endhint %}

To find the name of any particular task, click on existing instance in Treeherder, then look for the "job name" in the lower-left corner of the page.

##### Adding tasks to an empty Try run

If you commit with neither Try syntax nor a `try_task_config.json` file (or you want to add to an existing run), you can one or more tasks using Treeherder. Once the decision (D) task has completed, click the drop-down arrow to the right of it, and choose "Add new jobs".

## Finding Your Results on Treeherder

After your push completes, you can view the build and test results in [Treeherder](https://treeherder.mozilla.org/#/jobs?repo=try-comm-central).

### Step-by-Step

1. Open [Treeherder for try-comm-central](https://treeherder.mozilla.org/#/jobs?repo=try-comm-central) in your browser.
2. Your push should appear as a row at the top of the list (filtered by `repo=try-comm-central`). If you don't see it, make sure you're selecting the correct repository — **try-comm-central**, not `try` or `comm-central`.
3. Each row shows a set of jobs: builds (labeled "B" or "Ba") and tests (labeled "T"). Click on any job icon to see details.
4. **To download an installable build:** Click a green "B" (opt build) or "Ba" (artifact build) for your platform (Windows, Linux, or macOS), then click **"Artifacts and Debugging Tools"** in the job detail panel, and download the installer file (`target.installer.exe`, `target.tar.bz2`, or `target.dmg`).

### Understanding the Jobs View

| Column | Description |
|---|---|
| **B** (orange) | Full (non-artifact) build |
| **Ba** (green) | Artifact build |
| **T** (blue/green) | Test job |
| **D** (blue) | Decision task (start of the pipeline) |

Click the dropdown arrow next to the decision (D) task to add new jobs manually, or to re-trigger a failed job.

### Troubleshooting

- **Push not showing up:** Wait a few minutes for the decision task to run. Check your push log for confirmation that the push succeeded.
- **Jobs failing immediately:** The decision task may have failed due to configuration issues. Click the "D" job and check the log for error messages.
- **Results for wrong platform:** Double-check that you pushed to `try-comm-central` and not `comm-central` or `try`.

## Testing Firefox patches

If you have changes that affect Firefox main, you may wish to do a Try run to check Thunderbird isn't broken. Here's how:

1. In the root directory of your Firefox repository, apply your patch. Then run `./mach try empty` to push to the mozilla-central Try repository. You'll need to know the revision number of your push, which will be in the message printed to the console.
2. Move to the root directory of your Thunderbird repository.
3. Modify the file `.gecko_rev.yml` – change `GECKO_HEAD_REPOSITORY` to [`https://hg.mozilla.org/try`](https://hg.mozilla.org/try), and `GECKO_HEAD_REV` to point to the revision from step 1.
4. Now push to try-comm-central as per usual.

You can change `.gecko_rev.yml` to point to any revision on the mozilla-\* trees to test your comm-central patch against them.

{% hint style="info" %}
It's not required, but you _should_ base your Thunderbird patch on a known good revision of Thunderbird main (probably the tip), and your Firefox patch on the corresponding Firefox revision (also probably the tip). Otherwise changes made to one tree but not the other (such as build configuration changes) can cause problems.

To find the matching revision, open the log of the comm-central decision (D) task and search for "built from mozilla-central revision".
{% endhint %}

## Testing Beta, Release, or ESR patches

When doing a Try run for patches to Beta, Release, or ESR, the steps are the same as above. (For example, you do not need to change anything in your `hgrc` file or git origin.) The try server is smart enough to automatically detect which one to build and test. This works because of the `.gecko_rev.yml` file. Note that some things might not work the same way as on `comm-central` (e.g. the `--artifact` option only works on `comm-central`).


## Testing with Non-Tip mozilla-central

Sometimes you need to test a Thunderbird patch against a specific version of Firefox/mozilla-central (not the latest tip). This is useful when:

1. The Thunderbird change depends on a specific mozilla-central revision
2. You're backporting a fix to an older release

### Steps

1. Find the mozilla-central revision you need (check the `.gecko_rev.yml` file or commit messages)
2. In the Thunderbird repository root, edit `.gecko_rev.yml`:

```yaml
GECKO_HEAD_REPOSITORY: https://hg.mozilla.org/mozilla-central
GECKO_HEAD_REV: <specific-revision-here>
```

3. Push to try-comm-central as usual
4. The Try server will build against the specified mozilla-central revision

{% hint style="warning" %}
Be careful when mixing revisions. Changes to build configuration in mozilla-central but not comm-central (or vice versa) can cause build failures.
{% endhint %}

## Testing Comm-Central patches with custom mozilla-central revisions

If you have a specific mozilla-central revision and want to test comm-central patches against it:

1. Edit `.gecko_rev.yml` in the Thunderbird source:
```yaml
GECKO_HEAD_REPOSITORY: https://hg.mozilla.org/try
GECKO_HEAD_REV: <mozilla-central-revision>
```

2. Push your comm-central patch to try-comm-central as usual.

For more details, see the [Testing Firefox patches](#testing-firefox-patches) section above.
