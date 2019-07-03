## How pages are localized

We use the [`next-i18next`](https://github.com/isaachinman/next-i18next) library to provide localized text. In the current implementation, that text is extracted from JSON files that map string identifier tags to strings in the desired language. 

To get the text for a localized string, use the `t` function, or the `withTranslation` method, both from the i18n library.

There are two sources for textual data in this app:

1. The localized UX strings are stored in a language-specific directory using the [ISO 639 two-letter code for languages](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) under the `static/locales` directory. So for example, English text (language code 'en') is found in `static/locales/en/data`, while Spanish text (language code 'es') is found in `static/locales/es/data`.

2. In the current implementation, the data used to show descriptions of programs is in `/content/<language code>/data/categories.json`. The data used to show detailed information about a program is in `/content/<language code>/data/programs.json`. Eventually, the content in these files will be migrated to a Content Management System (CMS), and the process for localization will change.

Ideally, you'll be localizing both the UX strings and the information about programs.

We're using the "locale subpaths" feature of `next-i18next`. If you're using other middleware components in addition to `next-i18next`, or if you're encountering issues with setting up routing in your React components, be sure to read [the appropriate section of the `next-i18next` README file](https://github.com/isaachinman/next-i18next#5-locale-subpaths).

## How to localize UX strings

1. Update the list of supported languages in `localization/i18n.js`. This example shows how to add support for French ('fr') to the list:

``` js
module.exports = new NextI18Next({
   otherLanguages: ['es', 'fr'],
```

2. In the `static/locales` directory, create a new subdirectory named with the two-letter code for the new language. Here, that means creating `static/locales/fr`.

3. Copy the contents of the `static/locales/en` directory (recursively, get the whole tree) into the new `static/locales/fr` directory.

4. Translate the English strings in `static/locales/fr` into French strings. 

    **NOTE:**
    * The format of the UX string files is `"tag": "value"`. Change only the values, not the tags.

5. You must rebuild and redeploy the app to make the updated UX string values available.

6. To test, after you rebuild and redeploy, set your browser language settings to use French, and navigate to the site. You should see French text for all the UX components. Check closely to ensure that there are no English strings, that URLs still work, and that there are no missing strings or images, and that localized text is not cut off when it is displayed in the UX.

## How to localize program description data

1. Localize the UX before you localize program descriptions.

2. In the `content` directory, create a new subdirectory named with the two-letter code for the new language. Here, that means creating `content/fr`.

3. Copy the contents of the `content/en` directory (recursively, get the whole tree) into the new `content/fr` directory.

4. Translate the English strings in `content/fr/data/programs.json` and `content/fr/data/categories.json` into French strings. 

   **NOTE:**

   * The format of the data in these files is `"tag": "value"`. Change only the values, not the tags. The other punctuation marks in these files are significant. Don't change, add, or delete anything outside of the double quote marks surrounding a string value.

   * Do not change phone numbers or email addresses unless you are sure that the change is specifically for people using the new language. (For example, if a program had a special contact number or email address for people who speak French, then change those values for French.)

   * If you are providing new, language-appropriate icons or images, and only if you are doing so, change the URLs for those icons or images in the JSON files. If you're not changing the images, don't touch the URLs.

   * If a URL leads to a site that provides localized content for the same language you're adding, first determine whether the URL already in the file gets properly redirected to localized content by the target site. Change the URL to a language-specific URL *only* if the site doesn't already redirect appropriately.

5. Program content is loaded dynamically, so you don't need to rebuild the site after changing or adding it. You do need to ensure that the new files are deployed to the live site, though.

6. To test, set your browser language settings to use French, and navigate to the site. You should see French text for all the program categories and program details. Check closely to ensure that there are no English strings, that URLs still work, and that there are no missing strings or images, and that localized text is not cut off when it is displayed in the UX.

