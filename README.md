# Emacs Cheat Sheet

## Installation and Setup

### Installation
```bash
# Ubuntu/Debian
sudo apt update && sudo apt install emacs

# macOS
brew install emacs
# Or with GUI support
brew install --cask emacs

# Windows
winget install GNU.Emacs

# Build from source
git clone https://github.com/emacs-mirror/emacs.git
cd emacs && ./configure && make && sudo make install
```

### Initial Configuration
```bash
# Create config directory
mkdir -p ~/.emacs.d

# Basic init.el
echo '(setq inhibit-startup-message t)' > ~/.emacs.d/init.el
```

## Essential Key Bindings

### File Operations
| Key Binding | Action |
|-------------|---------|
| `C-x C-f` | Find file (open) |
| `C-x C-s` | Save file |
| `C-x s` | Save all buffers |
| `C-x C-w` | Save as |
| `C-x C-c` | Exit Emacs |
| `C-x C-r` | Find file read-only |
| `C-x i` | Insert file |
| `C-x C-v` | Find alternate file |

### Buffer Management
| Key Binding | Action |
|-------------|---------|
| `C-x b` | Switch buffer |
| `C-x C-b` | List buffers |
| `C-x k` | Kill buffer |
| `C-x C-q` | Toggle read-only |
| `C-x 4 b` | Switch buffer in other window |
| `C-x 5 b` | Switch buffer in other frame |
| `C-x <- / ->` | Previous/Next buffer |

### Window Management
| Key Binding | Action |
|-------------|---------|
| `C-x 0` | Delete current window |
| `C-x 1` | Delete other windows |
| `C-x 2` | Split window horizontally |
| `C-x 3` | Split window vertically |
| `C-x o` | Switch to other window |
| `C-x ^` | Enlarge window |
| `C-x {` / `C-x }` | Shrink/Enlarge window horizontally |
| `C-x +` | Balance windows |

### Navigation
| Key Binding | Action |
|-------------|---------|
| `C-f` / `C-b` | Forward/Backward character |
| `C-n` / `C-p` | Next/Previous line |
| `M-f` / `M-b` | Forward/Backward word |
| `C-a` / `C-e` | Beginning/End of line |
| `M-a` / `M-e` | Beginning/End of sentence |
| `M-<` / `M->` | Beginning/End of buffer |
| `C-v` / `M-v` | Page down/up |
| `M-g M-g` | Go to line |

### Editing
| Key Binding | Action |
|-------------|---------|
| `C-d` | Delete character |
| `M-d` | Delete word |
| `C-k` | Kill line |
| `M-k` | Kill sentence |
| `C-w` | Kill region |
| `M-w` | Copy region |
| `C-y` | Yank (paste) |
| `M-y` | Yank pop |
| `C-x r k` | Kill rectangle |
| `C-x r y` | Yank rectangle |

### Search and Replace
| Key Binding | Action |
|-------------|---------|
| `C-s` | Incremental search forward |
| `C-r` | Incremental search backward |
| `M-s w` | Word search |
| `M-s _` | Symbol search |
| `M-%` | Query replace |
| `M-x replace-string` | Replace string |
| `M-x occur` | Find all occurrences |
| `M-x grep` | Grep in files |

### Help System
| Key Binding | Action |
|-------------|---------|
| `C-h k` | Describe key |
| `C-h f` | Describe function |
| `C-h v` | Describe variable |
| `C-h m` | Describe mode |
| `C-h b` | Describe bindings |
| `C-h a` | Apropos command |
| `C-h i` | Info system |
| `C-h t` | Tutorial |

## Configuration

### Basic init.el Configuration
```elisp
;;; ~/.emacs.d/init.el

;; Remove startup message
(setq inhibit-startup-message t)

;; Remove menu bar, tool bar, scroll bar
(menu-bar-mode -1)
(tool-bar-mode -1)
(scroll-bar-mode -1)

;; Show line numbers
(global-display-line-numbers-mode 1)

;; Enable column numbers
(column-number-mode 1)

;; Highlight current line
(global-hl-line-mode 1)

;; Show matching parentheses
(show-paren-mode 1)

;; Enable word wrap
(global-visual-line-mode 1)

;; Set default tab width
(setq-default tab-width 4)
(setq-default indent-tabs-mode nil)

;; Auto-save settings
(setq auto-save-default t)
(setq auto-save-timeout 20)
(setq auto-save-interval 200)

;; Backup settings
(setq backup-directory-alist '(("." . "~/.emacs.d/backups")))
(setq backup-by-copying t)
(setq delete-old-versions t)
(setq kept-new-versions 5)
(setq kept-old-versions 2)
(setq version-control t)

;; Custom key bindings
(global-set-key (kbd "C-x g") 'magit-status)
(global-set-key (kbd "C-c c") 'comment-or-uncomment-region)
(global-set-key (kbd "C-c d") 'duplicate-line)

;; Custom functions
(defun duplicate-line()
  (interactive)
  (move-beginning-of-line 1)
  (kill-line)
  (yank)
  (open-line 1)
  (next-line 1)
  (yank))

;; Theme
(load-theme 'wombat t)

;; Font
(set-face-attribute 'default nil :font "Monaco-12")
```

### Package Management with package.el
```elisp
;; Package configuration
(require 'package)

(setq package-archives '(("melpa" . "https://melpa.org/packages/")
                         ("elpa" . "https://elpa.gnu.org/packages/")))

(package-initialize)

;; Bootstrap use-package
(unless (package-installed-p 'use-package)
  (package-refresh-contents)
  (package-install 'use-package))

(eval-when-compile
  (require 'use-package))

;; Always ensure packages are installed
(setq use-package-always-ensure t)
```

### Modern Configuration with use-package
```elisp
;; Theme
(use-package doom-themes
  :config
  (load-theme 'doom-one t)
  (doom-themes-visual-bell-config)
  (doom-themes-neotree-config)
  (doom-themes-org-config))

;; Modeline
(use-package doom-modeline
  :init (doom-modeline-mode 1)
  :custom
  (doom-modeline-height 15)
  (doom-modeline-bar-width 6)
  (doom-modeline-lsp t)
  (doom-modeline-github nil)
  (doom-modeline-mu4e nil)
  (doom-modeline-irc t)
  (doom-modeline-minor-modes t)
  (doom-modeline-persp-name nil)
  (doom-modeline-buffer-file-name-style 'truncate-except-project)
  (doom-modeline-major-mode-icon nil))

;; Icons
(use-package all-the-icons
  :if (display-graphic-p))

;; Which-key
(use-package which-key
  :init (which-key-mode)
  :diminish which-key-mode
  :config
  (setq which-key-idle-delay 1))

;; Ivy completion
(use-package ivy
  :diminish
  :bind (("C-s" . swiper)
         :map ivy-minibuffer-map
         ("TAB" . ivy-alt-done)
         ("C-l" . ivy-alt-done)
         ("C-j" . ivy-next-line)
         ("C-k" . ivy-previous-line)
         :map ivy-switch-buffer-map
         ("C-k" . ivy-previous-line)
         ("C-l" . ivy-done)
         ("C-d" . ivy-switch-buffer-kill)
         :map ivy-reverse-i-search-map
         ("C-k" . ivy-previous-line)
         ("C-d" . ivy-reverse-i-search-kill))
  :config
  (ivy-mode 1))

;; Counsel
(use-package counsel
  :bind (("M-x" . counsel-M-x)
         ("C-x b" . counsel-ibuffer)
         ("C-x C-f" . counsel-find-file)
         :map minibuffer-local-map
         ("C-r" . 'counsel-minibuffer-history)))

;; Projectile
(use-package projectile
  :diminish projectile-mode
  :config (projectile-mode)
  :custom ((projectile-completion-system 'ivy))
  :bind-keymap
  ("C-c p" . projectile-command-map)
  :init
  (when (file-directory-p "~/Projects/Code")
    (setq projectile-project-search-path '("~/Projects/Code")))
  (setq projectile-switch-project-action #'projectile-dired))

;; Magit
(use-package magit
  :custom
  (magit-display-buffer-function #'magit-display-buffer-same-window-except-diff-v1))

;; Company mode (completion)
(use-package company
  :after lsp-mode
  :hook (lsp-mode . company-mode)
  :bind (:map company-active-map
              ("<tab>" . company-complete-selection))
  (:map lsp-mode-map
        ("<tab>" . company-indent-or-complete-common))
  :custom
  (company-minimum-prefix-length 1)
  (company-idle-delay 0.0))

;; LSP Mode
(use-package lsp-mode
  :commands (lsp lsp-deferred)
  :hook (lsp-mode . lsp-enable-which-key-integration)
  :init
  (setq lsp-keymap-prefix "C-c l")
  :config
  (lsp-enable-which-key-integration t))

;; LSP UI
(use-package lsp-ui
  :hook (lsp-mode . lsp-ui-mode)
  :custom
  (lsp-ui-doc-position 'bottom))

;; Language-specific configurations
(use-package python-mode
  :hook (python-mode . lsp-deferred))

(use-package js2-mode
  :mode "\\.js\\'"
  :hook (js2-mode . lsp-deferred))

(use-package typescript-mode
  :mode "\\.ts\\'"
  :hook (typescript-mode . lsp-deferred))

(use-package rust-mode
  :hook (rust-mode . lsp-deferred))
```

## Org-mode

### Basic Org-mode
```org
* TODO Learn Org-mode
** TODO Understand basic syntax
   - [X] Headers and structure
   - [ ] Lists and checkboxes
   - [ ] Links and formatting
** TODO Learn advanced features
   DEADLINE: <2023-12-31 Sun>
   - [ ] Agenda
   - [ ] Tables
   - [ ] Code blocks
   
* Project Planning
** DONE Set up development environment
   CLOSED: [2023-06-01 Thu 14:30]
** IN-PROGRESS Implement feature A
   - State "IN-PROGRESS" from "TODO" [2023-06-02 Fri 09:00]
** TODO Code review and testing
   SCHEDULED: <2023-06-10 Sat>

* Notes
** Meeting Notes - 2023-06-01
   - Attendees: Alice, Bob, Charlie
   - Discussed project timeline
   - Action items:
     - [ ] Alice: Update documentation
     - [ ] Bob: Fix bug #123
     - [ ] Charlie: Prepare demo

#+BEGIN_SRC python
def hello_world():
    print("Hello, World!")

hello_world()
#+END_SRC
```

### Org-mode Key Bindings
| Key Binding | Action |
|-------------|---------|
| `TAB` | Cycle folding |
| `S-TAB` | Global cycle folding |
| `M-RET` | New heading |
| `M-S-RET` | New TODO heading |
| `C-c C-t` | Toggle TODO state |
| `C-c C-s` | Schedule |
| `C-c C-d` | Deadline |
| `C-c C-c` | Toggle checkbox |
| `C-c a` | Agenda |
| `C-c C-e` | Export |

### Org-mode Configuration
```elisp
(use-package org
  :config
  (setq org-ellipsis " ▾")
  (setq org-agenda-start-with-log-mode t)
  (setq org-log-done 'time)
  (setq org-log-into-drawer t)
  
  (setq org-agenda-files
        '("~/Documents/Tasks.org"
          "~/Documents/Habits.org"
          "~/Documents/Birthdays.org"))

  (setq org-todo-keywords
        '((sequence "TODO(t)" "NEXT(n)" "|" "DONE(d!)")
          (sequence "BACKLOG(b)" "PLAN(p)" "READY(r)" "ACTIVE(a)" 
                    "REVIEW(v)" "WAIT(w@/!)" "HOLD(h)" "|" "COMPLETED(c)" "CANC(k@)")))

  (setq org-refile-targets
        '(("Archive.org" :maxlevel . 1)
          ("Tasks.org" :maxlevel . 1)))

  ;; Save Org buffers after refiling
  (advice-add 'org-refile :after 'org-save-all-org-buffers)

  (setq org-tag-alist
        '((:startgroup)
          ; Put mutually exclusive tags here
          (:endgroup)
          ("@errand" . ?E)
          ("@home" . ?H)
          ("@work" . ?W)
          ("agenda" . ?a)
          ("planning" . ?p)
          ("publish" . ?P)
          ("batch" . ?b)
          ("note" . ?n)
          ("idea" . ?i)))

  ;; Configure custom agenda views
  (setq org-agenda-custom-commands
        '(("d" "Dashboard"
           ((agenda "" ((org-deadline-warning-days 7)))
            (todo "NEXT"
                  ((org-agenda-overriding-header "Next Tasks")))
            (tags-todo "agenda/ACTIVE" ((org-agenda-overriding-header "Active Projects")))))

          ("n" "Next Tasks"
           ((todo "NEXT"
                  ((org-agenda-overriding-header "Next Tasks")))))

          ("W" "Work Tasks" tags-todo "+@work-email")

          ("e" tags-todo "+TODO=\"NEXT\"+Effort<15&+Effort>0"
           ((org-agenda-overriding-header "Low Effort Tasks")
            (org-agenda-max-todos 20)
            (org-agenda-files org-agenda-files)))))

  (setq org-capture-templates
        `(("t" "Tasks / Projects")
          ("tt" "Task" entry (file+olp "~/Documents/Tasks.org" "Inbox")
           "* TODO %?\n  %U\n  %a\n  %i" :empty-lines 1)

          ("j" "Journal Entries")
          ("jj" "Journal" entry
           (file+olp+datetree "~/Documents/Journal.org")
           "\n* %<%I:%M %p> - Journal :journal:\n\n%?\n\n"
           :clock-in :clock-resume
           :empty-lines 1)
          ("jm" "Meeting" entry
           (file+olp+datetree "~/Documents/Journal.org")
           "* %<%I:%M %p> - %a :meetings:\n\n%?\n\n"
           :clock-in :clock-resume
           :empty-lines 1)))

  (define-key global-map (kbd "C-c j")
    (lambda () (interactive) (org-capture nil "jj"))))
```

## Programming and Development

### Language Support
```elisp
;; Python
(use-package python-mode
  :ensure t
  :hook (python-mode . lsp-deferred)
  :custom
  (python-shell-interpreter "python3"))

;; Web development
(use-package web-mode
  :mode ("\\.html?\\'" "\\.css\\'" "\\.jsx?\\'")
  :config
  (setq web-mode-markup-indent-offset 2)
  (setq web-mode-css-indent-offset 2)
  (setq web-mode-code-indent-offset 2))

;; Markdown
(use-package markdown-mode
  :commands (markdown-mode gfm-mode)
  :mode (("README\\.md\\'" . gfm-mode)
         ("\\.md\\'" . markdown-mode)
         ("\\.markdown\\'" . markdown-mode))
  :init (setq markdown-command "multimarkdown"))

;; YAML
(use-package yaml-mode
  :mode "\\.ya?ml\\'")

;; JSON
(use-package json-mode
  :mode "\\.json\\'")

;; Docker
(use-package dockerfile-mode
  :mode "Dockerfile\\'")
```

### Development Tools
```elisp
;; Terminal emulator
(use-package vterm
  :commands vterm
  :config
  (setq term-prompt-regexp "^[^#$%>\n]*[#$%>] *")
  (setq vterm-shell "bash")
  (setq vterm-max-scrollback 10000))

;; File tree
(use-package treemacs
  :ensure t
  :defer t
  :init
  (with-eval-after-load 'winum
    (define-key winum-keymap (kbd "M-0") #'treemacs-select-window))
  :config
  (progn
    (setq treemacs-collapse-dirs                   (if treemacs-python-executable 3 0)
          treemacs-deferred-git-apply-delay        0.5
          treemacs-directory-name-transformer      #'identity
          treemacs-display-in-side-window          t
          treemacs-eldoc-display                   'simple
          treemacs-file-event-delay                5000
          treemacs-file-extension-regex            treemacs-last-period-regex-value
          treemacs-file-follow-delay               0.2
          treemacs-file-name-transformer           #'identity
          treemacs-follow-after-init               t
          treemacs-expand-after-init               t
          treemacs-find-workspace-method           'find-for-file-or-pick-first
          treemacs-git-command-pipe                ""
          treemacs-goto-tag-strategy               'refetch-index
          treemacs-indentation                     2
          treemacs-indentation-string              " "
          treemacs-is-never-other-window           nil
          treemacs-max-git-entries                 5000
          treemacs-missing-project-action          'ask
          treemacs-move-forward-on-expand          nil
          treemacs-no-png-images                   nil
          treemacs-no-delete-other-windows         t
          treemacs-project-follow-cleanup          nil
          treemacs-persist-file                    (expand-file-name ".cache/treemacs-persist" user-emacs-directory)
          treemacs-position                        'left
          treemacs-read-string-input               'from-child-frame
          treemacs-recenter-distance               0.1
          treemacs-recenter-after-file-follow      nil
          treemacs-recenter-after-tag-follow       nil
          treemacs-recenter-after-project-jump     'always
          treemacs-recenter-after-project-expand   'on-distance
          treemacs-litter-directories              '("/node_modules" "/.venv" "/.cask")
          treemacs-show-cursor                     nil
          treemacs-show-hidden-files               t
          treemacs-silent-filewatch                nil
          treemacs-silent-refresh                  nil
          treemacs-sorting                         'alphabetic-asc
          treemacs-select-when-already-in-treemacs 'move-back
          treemacs-space-between-root-nodes        t
          treemacs-tag-follow-cleanup              t
          treemacs-tag-follow-delay                1.5
          treemacs-text-scale                      nil
          treemacs-user-mode-line-format           nil
          treemacs-user-header-line-format         nil
          treemacs-wide-toggle-width               70
          treemacs-width                           35
          treemacs-width-increment                 1
          treemacs-width-is-initially-locked       t
          treemacs-workspace-switch-cleanup        nil)

    ;; The default width and height of the icons is 22 pixels. If you are
    ;; using a Hi-DPI display, uncomment this to double the icon size.
    ;;(treemacs-resize-icons 44)

    (treemacs-follow-mode t)
    (treemacs-filewatch-mode t)
    (treemacs-fringe-indicator-mode 'always)
    (when treemacs-python-executable
      (treemacs-git-commit-diff-mode t))

    (pcase (cons (not (null (executable-find "git")))
                 (not (null treemacs-python-executable)))
      (`(t . t)
       (treemacs-git-mode 'deferred))
      (`(t . nil)
       (treemacs-git-mode 'simple)))

    (treemacs-hide-gitignored-files-mode nil))
  :bind
  (:map global-map
        ("M-0"       . treemacs-select-window)
        ("C-x t 1"   . treemacs-delete-other-windows)
        ("C-x t t"   . treemacs)
        ("C-x t d"   . treemacs-select-directory)
        ("C-x t B"   . treemacs-bookmark)
        ("C-x t C-t" . treemacs-find-file)
        ("C-x t M-t" . treemacs-find-tag)))

;; Git integration
(use-package diff-hl
  :config
  (global-diff-hl-mode))

;; Multiple cursors
(use-package multiple-cursors
  :bind (("C-S-c C-S-c" . mc/edit-lines)
         ("C->" . mc/mark-next-like-this)
         ("C-<" . mc/mark-previous-like-this)
         ("C-c C-<" . mc/mark-all-like-this)))
```

## Best Practices and Tips

### Performance Optimization
```elisp
;; Increase garbage collection threshold
(setq gc-cons-threshold 100000000)

;; Increase read process output max
(setq read-process-output-max (* 1024 1024))

;; Reduce startup time
(setq package-enable-at-startup nil)

;; Native compilation settings (Emacs 28+)
(when (and (fboundp 'native-comp-available-p)
           (native-comp-available-p))
  (setq native-comp-async-report-warnings-errors nil)
  (setq native-comp-deferred-compilation t)
  (add-to-list 'native-comp-eln-load-path 
               (expand-file-name "eln-cache/" user-emacs-directory)))
```

### Workflow Tips
1. **Master the Meta key**: `M-x` is your command center
2. **Use registers**: `C-x r s` to store, `C-x r i` to insert
3. **Learn keyboard macros**: `F3` to start, `F4` to end/repeat
4. **Use bookmarks**: `C-x r m` to set, `C-x r b` to jump
5. **Utilize kill ring**: `M-y` to cycle through previous kills
6. **Master search**: `C-s` and `C-r` for incremental search
7. **Use Dired**: File management within Emacs

### Customization Tips
- Use `M-x customize` for GUI-based configuration
- Keep init.el organized with `use-package`
- Use separate files for different configurations
- Enable `lexical-binding` in files: `;;; -*- lexical-binding: t -*-`

## Troubleshooting Common Issues

### Performance Issues
```elisp
;; Profile startup time
;; Add to beginning of init.el
(add-hook 'emacs-startup-hook
          (lambda ()
            (message "Emacs ready in %s with %d garbage collections."
                     (format "%.2f seconds"
                             (float-time
                              (time-subtract after-init-time before-init-time)))
                     gcs-done)))

;; Debug slow packages
(use-package benchmark-init
  :ensure t
  :config
  ;; To disable collection of benchmark data after init is done.
  (add-hook 'after-init-hook 'benchmark-init/deactivate))
```

### Package Issues
```elisp
;; Refresh package contents
M-x package-refresh-contents

;; Reinstall package
M-x package-reinstall

;; Check package status
M-x list-packages
```

### Configuration Debugging
```elisp
;; Start with minimal config
emacs -Q

;; Debug init file
emacs --debug-init

;; Toggle debug on error
M-x toggle-debug-on-error
```

## Official Documentation Links

- [GNU Emacs Manual](https://www.gnu.org/software/emacs/manual/html_node/emacs/)
- [Emacs Lisp Introduction](https://www.gnu.org/software/emacs/manual/html_node/eintr/)
- [Emacs Lisp Reference](https://www.gnu.org/software/emacs/manual/html_node/elisp/)
- [Org Mode Manual](https://orgmode.org/manual/)
- [Magit User Manual](https://magit.vc/manual/magit/)
- [MELPA Package Repository](https://melpa.org/)
- [EmacsWiki](https://www.emacswiki.org/)
- [Awesome Emacs](https://github.com/emacs-tw/awesome-emacs)