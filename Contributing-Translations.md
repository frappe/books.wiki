If you want to use Frappe Books in a different language and would like to
contribute to adding support for this language please read this.

To contribute translations, you will:
1. Have to set up a development instance of Frappe Books: [ref](https://github.com/frappe/books#development).
2. Need a GitHub account to share your contributions: [ref](https://docs.github.com/en/get-started/signing-up-for-github/signing-up-for-a-new-github-account).
3. Create a Pull Request once you have made the updates: [ref](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).

There are two parts to translations:
1. Ensuring that the translate function is being called on the string.
2. Ensuring that the translated string is available.

I have explained both in sufficient detail below, if something isn't clear, feel
free to create an [issue](https://github.com/frappe/books/issues/new).


## Is the translate function is being called?

In Frappe Books user-facing strings are passed through the translate function.
If some strings are not being translated in the language you are using then
these strings may not be passed through this function.

This is what a translate string looks like:

```javascript
import { t } from 'frappe';

const translatedString = t`This string will be translated.`;
```

To translate a string you need to use the above syntax, this is called a [Tagged
Template](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#tagged_templates). This allows for variables to be easily interpolated into the string being
translated:

```javascript
import { t } from 'frappe';

const interpolatedString = t`Are you sure you want to cancel ${doctype} ${name}?`;
```

If the string in question is not being translated, first search for the string,
you will find some normal string such as this:

```javascript
const someString = 'Make a payment?';
```

You'll have to change this to:

```javascript
import { t } from 'frappe';

const someString = t`Make a payment?`;
```

_Note: don't forget to import `t`, else there will be errors._


## Is the translated string available?

All translated strings are stored in
[books/translations](https://github.com/frappe/books/tree/master/translations)
as `.csv` files.

### Generating the Language File

If you want to generate a new file for your translations then run the following
command:

```bash
yarn script:translate -l [language_code]
```

For example, if you want to generate a file for Russian:

```bash
yarn script:translate -l ru
```

Here `ru` is the [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) code for Russian.

If there are locale-wise variations in your language, you can also use locale codes such as `en-US` which is the code for American English.

### Adding Translations

In the translation file, each line will have a different translation, example line:
```
`${0} ${1} already exists.`,
```

You will have to add the translation after the comma, example for French:
```
`${0} ${1} already exists.`,`${0} ${1} existe d√©j√†.`
```

The `${0}` and `${1}` are variables that will be inserted when the app is
running. You can switch the indices depending on the grammar of your language.

_Note: don't forget to wrap the translated strings in backticks like so: \`string\`_

#### Update `languageCodeMap.js`
Once you add the file you will have to update [src/languageCodeMap.js](https://github.com/frappe/books/tree/master/src) with the Language and the language code.

### Updating the Language File

If you have passed new strings through the translate function and would like to add the translations for them, for your language, you will have to re-run the script:

```bash
yarn script:translate -l ru
```

This will add the missing lines to `ru.csv` (replace `ru` with your language's
code)

_Note: running the script without the -l flag will update all the files._

For more info on the script you can run:

```bash
yarn script:translate -h
```

### Editing the Translations

You can import the translations to [google sheets](https://sheets.new/), edit them and export them as CSV.
- [Importing into Sheets](https://support.google.com/docs/answer/40608)
- [Exporting from Sheets](https://support.google.com/docs/answer/49114)


## I have updated the file, now what?

If you have executed all the earlier steps correctly and have set up a develop
instance, on running
```
yarn electron:serve
```
you'll find that your strings have been translated.

Now you just have to create a [Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork). Once your pull request has been merged, your installed version of Frappe Books will receive the updated files. You don't have to wait for a release.



***


## *Don't*s of using `t`

Do not nest translations strings
```javascript
// VERY BAD
t`Don't ${ t`do` } this.`
```

Do not try to use the translation function as a function
```javascript
// VERY BAD
t("Don't do this.")
```

Do not use a backtick anywhere inside the string
```javascript
// VERY BAD
t`Don't do \`this.\``
```

## *Can*s of using `t`

You can wrap a translation string
```javascript
t`This is a wrapped string. This is allowed
  because long lines suck. You can also
  insert ${variables} like normal.`
```
---

Shameless blog plug: [Enabling Translations](https://frappebooks.com/tech/enabling_translations)