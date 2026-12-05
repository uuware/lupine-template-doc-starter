# lupine-template-doc-starter

A documentation site from Markdown files: a web site, and an app for iOS, Android, macOS and Windows. Made with [Lupine.js](https://github.com/uuware/lupine.js) · [Live demo](https://uuware.github.io/lupine-template-doc-starter/)

<!-- screenshots macos=1 windows=2 web=/ ios=2,3 android=4,5 -->
<table>
  <tr><th>macOS</th><th>Windows</th><th>Web</th></tr>
  <tr><td><a href="apps/lupine-template-doc-starter/docs/macos-1-home.png"><img src="apps/lupine-template-doc-starter/docs/macos-1-home.png" width="253" alt="macOS"></a></td><td><a href="apps/lupine-template-doc-starter/docs/windows-2-page.png"><img src="apps/lupine-template-doc-starter/docs/windows-2-page.png" width="253" alt="Windows"></a></td><td><a href="apps/lupine-template-doc-starter/docs/web-1.png"><img src="apps/lupine-template-doc-starter/docs/web-1.png" width="253" alt="Web"></a></td></tr>
</table>
<table>
  <tr><th colspan="2">iOS</th><th colspan="2">Android</th></tr>
  <tr><td><a href="apps/lupine-template-doc-starter/docs/ios-2-page.png"><img src="apps/lupine-template-doc-starter/docs/ios-2-page.png" width="183" alt="iOS"></a></td><td><a href="apps/lupine-template-doc-starter/docs/ios-3-sidebar.png"><img src="apps/lupine-template-doc-starter/docs/ios-3-sidebar.png" width="183" alt="iOS"></a></td><td><a href="apps/lupine-template-doc-starter/docs/android-4-chinese.png"><img src="apps/lupine-template-doc-starter/docs/android-4-chinese.png" width="183" alt="Android"></a></td><td><a href="apps/lupine-template-doc-starter/docs/android-5-dark.png"><img src="apps/lupine-template-doc-starter/docs/android-5-dark.png" width="183" alt="Android"></a></td></tr>
</table>
<!-- /screenshots -->

## A new project from it

```bash
npx create-lupine@latest my-docs
# choose doc-starter
```

## Or this repository

```bash
npm install
cp .env-sample .env                                   # then fill in the keys (CRYPTO_KEY ...)
npm run dev                                           # the site, http://localhost:11080
npm run native -- macos   --app=lupine-template-doc-starter --run
npm run native -- ios     --app=lupine-template-doc-starter --run
npm run native -- android --app=lupine-template-doc-starter --run
npm run native -- windows --app=lupine-template-doc-starter --run
npm run native -- test macos --app=lupine-template-doc-starter            # its tests
```

The pages are in `apps/lupine-template-doc-starter/app/markdown`: `index.md` lists the languages, `<lang>/index.md` has the title, the navigation, the sidebar and the home page. The apps for phones and desktops need their tools (Xcode, Android Studio, Visual Studio): `npx lupine-native doctor` tells what is missing. See [Getting started](https://uuware.github.io/lupine.js/en/native/started).

## GitHub Pages

`npm run build`, then `npm run cp-docs` copies the page to `docs/`; in the settings of the repository, Pages from the `docs` folder of the branch. In a repository of another name, rename the folder `apps/lupine-template-doc-starter/web/src/lupine-template-doc-starter` and the paths in its `index.tsx`, `index.html`, `404.html` and in `lupine.json`.

---

Powered by [Lupine.js](https://github.com/uuware/lupine.js). If you find it helpful, a star on [GitHub](https://github.com/uuware/lupine.js) is always appreciated ⭐️
