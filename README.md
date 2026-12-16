# CRYJSP

<p align="center">
  <img src="icon.png" alt="CRYJSP Logo" width="128" height="128" />
</p>

A custom Visual Studio Code extension that combines **Jakarta Server Pages (JSP)** syntax highlighting with HTML tag completions, JSTL/JSP snippets, and Java class navigation.

**Author:** [Alp KIRAY](https://cryalp.com)

---

## Features
* **Syntax Highlighting:** Full TextMate grammar support for JSP directives (`<%@ ... %>`), scriptlets (`<% ... %>`), expressions (`<%= ... %>`), declarations (`<%! ... %>`), and embedded HTML/Java.
* **HTML & JSP Completions:** Auto-closing HTML tags, attribute IntelliSense, JSP directives (`page`, `include`, `taglib`), and standard actions (`<jsp:include>`, `<jsp:useBean>`, etc.) inside `.jsp`, `.jspx`, and `.jspf` files.
* **JSTL & JSP Snippets:** Built-in snippets for common JSP blocks, directives, and JSTL taglibs.
* **Go to Definition:** Navigate directly to Java class definitions from JSP imports and scriptlet code, with multi-module Maven (`pom.xml`) support.

---

## Recommended VS Code Settings
To enable variable and word suggestions inside both HTML markup and embedded `<% ... %>` Java scriptlet blocks, add the following to your VS Code **`settings.json`**:

```json
{
  "[jsp]": {
    "editor.wordBasedSuggestions": "matchingDocuments",
    "editor.quickSuggestions": {
      "other": "on",
      "comments": "off",
      "strings": "on"
    },
    "editor.suggest.showWords": true
  },
  "[java]": {
    "editor.wordBasedSuggestions": "matchingDocuments",
    "editor.quickSuggestions": {
      "other": "on",
      "comments": "off",
      "strings": "on"
    },
    "editor.suggest.showWords": true
  }
}
```

### Extension Settings
* `jsp-support.javaSourcePaths`: Array of relative paths to search for Java source files within workspace folders (defaults to `["src/main/java"]`, plus automatic `pom.xml` detection).

---

## Credits & References
This extension merges components from two open-source Visual Studio Code extensions:
* **Syntax Grammar:** [JSP Language Support](https://visualstudio.com) by **Samuel Weinhardt** (`samuel-weinhardt.vscode-jsp-lang`)
* **Completions, Snippets & Java Navigation:** [JSP Support for vscode](https://visualstudio.com) by **zedeste** (`zedeste.support-jsp`)

---

## License
This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.