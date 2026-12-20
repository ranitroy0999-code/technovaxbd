# TechNovaX BD — APK download website

This is a static, mobile-friendly starter website. It is not live until you publish it with a hosting provider.

## 1) Add your APK details
Open `index.html` and find the `const apps = [` section near the bottom.
Replace the sample app with your own details. Set `downloadUrl` to the direct URL of the APK file.

Example:
```js
{
  name: "My App",
  version: "1.0.0",
  size: "24 MB",
  category: "Tools",
  description: "What the app does.",
  icon: "MA",
  downloadUrl: "https://example.com/releases/download/v1.0/my-app.apk"
}
```
You can add more app objects separated by commas.

## 2) Upload and publish
The site contains only HTML/CSS/JavaScript, so it can be hosted by a static website host. Create a new site/project with your chosen free host and upload the contents of this folder. Follow that host's current free-plan terms and usage limits.

A GitHub Pages project site can publish static HTML from a public repository. Read the official setup guide:
https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

Important: GitHub Pages is for static project/personal/organization sites and has usage restrictions. Review its current limits and terms before using it for an APK distribution catalog:
https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits

## 3) Host APK files
Do not put large APK binaries directly into the website source folder. Upload APKs to a file host or release-asset service that permits public downloads, then paste each direct asset URL into `downloadUrl`.
Make sure you own the apps or have permission to distribute them. Test each download link on an Android phone before sharing the site.

## 4) Before launch
- Replace the sample app details and add real APK download links.
- Add a real contact email/social link.
- Add a privacy policy if your apps collect or process user data.
- Scan APKs and explain app permissions accurately.
- Do not claim an app is safe or verified unless you have actually tested it.
