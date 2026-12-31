### EAF Camera

Camera application for the [Emacs Application Framework](https://github.com/emacs-eaf/emacs-application-framework).

### Load application
[Install EAF](https://github.com/emacs-eaf/emacs-application-framework#install) first, then add below code in your emacs config:

```Elisp
(add-to-list 'load-path "~/.emacs.d/site-lisp/emacs-application-framework/")
(require 'eaf)
(require 'eaf-camera)
```

### The keybinding of EAF Camera.

| Key   | Event   |
| :---- | :------ |
| `c` | js_capture |
| `<f12>` | open_devtools |


### Frontend development

Use Node.js 22.13+ (or a newer LTS) with npm. Run `npm ci`, `npm run lint`
and `npm run build`. EAF loads `dist/index.html` from disk and provides the
Qt WebChannel used to save photos. Run `npm run serve` for a browser preview.
