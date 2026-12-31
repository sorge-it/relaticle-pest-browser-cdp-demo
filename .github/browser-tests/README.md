# The browser tests of Relaticle with two packages

This demo fork runs the browser tests of [Relaticle](https://github.com/relaticle/relaticle) with
[pest-plugin-browser](https://github.com/pestphp/pest-plugin-browser) and with
[pest-plugin-browser-cdp](https://github.com/sorge-it/pest-plugin-browser-cdp).

- **The original** is Relaticle at commit
  [`ddd99262d7`](https://github.com/relaticle/relaticle/commit/ddd99262d718472d552a4c88b65dcdc5baf35c40), cloned from its own repository.
- **The fork** is one commit on top of it. In `composer.json` and `composer.lock`, that commit
  replaces pest-plugin-browser with pest-plugin-browser-cdp v1.2.0 from Packagist. It adds the
  notice at the top of the README and this directory. It replaces the workflows of the original with
  [its own](../workflows/browser-tests.yml). It changes no test and no application code.
- **Both runs** use the same machine, one after the other, with 4 processes, 4 CPUs and the same
  version of `chrome-headless-shell`.

## Run it yourself

You need Git, `make` and Docker with at least 4 CPUs and 8 GB of memory. In a clone of this fork, run:

```sh
make -C .github/browser-tests
```

It builds an image for each package, runs the tests with each and prints the comparison. The logs,
the JUnit reports and the measurements are then in `.github/browser-tests/output/`.

## Read the comparison

[Each run of the workflow](https://github.com/sorge-it/relaticle-pest-browser-cdp-demo/actions/workflows/browser-tests.yml) shows the
comparison in its summary. The CPU time is that of the container, with PostgreSQL and Redis. The
peak memory is that of Pest and the processes it starts. Each package runs once, so compare several
runs of the workflow before you rely on a small difference.

The workflow fails when a test fails only with pest-plugin-browser-cdp and this file does not
explain why. It also fails when a test is missing from the run with pest-plugin-browser-cdp, or when
no test passes with both. A test that skips itself, such as by the time of day, is only listed. A
newer commit of Relaticle first goes to the branch `candidate`. It becomes the default
branch `pest-plugin-browser-cdp` after the workflow passes.

## Tests that can fail only with pest-plugin-browser-cdp

Most runs have none. Each of these tests can lose a race against the page. pest-plugin-browser-cdp
needs less time between two steps, so it can get there before the page is ready.

- `Browser\Panel\MenusLayoutTest › it keeps the board view settings above the window edge`: the test reads
  the height of the menu once, with `script()`, right after the click. With both packages, the page
  sets that height in the frame after the click. A read before that frame gets 0.
- `Browser\CRM\RelationshipPickerTest › it moves a record from its holder after the steal is confirmed from the keyboard`:
  Filament ignores a click on a button while Livewire loads, and the search starts 300 ms after the
  last key. When Enter falls into the response of the search, the click is lost. With a response that
  comes 1.5 s later, the test also fails with pest-plugin-browser.


## License

Relaticle is under the
[GNU Affero General Public License v3.0](https://github.com/relaticle/relaticle/blob/ddd99262d718472d552a4c88b65dcdc5baf35c40/LICENSE), except
`packages/Cloud`, which has
[its own license](https://github.com/relaticle/relaticle/blob/ddd99262d718472d552a4c88b65dcdc5baf35c40/packages/Cloud/LICENSE).
pest-plugin-browser-cdp has
[its own licenses](https://github.com/sorge-it/pest-plugin-browser-cdp#license).
