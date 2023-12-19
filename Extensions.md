As of 12/19/2024

Extensions List
```
christian-kohler.npm-intellisense
christian-kohler.path-intellisense
codezombiech.gitignore
dbaeumer.vscode-eslint
deque-systems.vscode-axe-linter
eamodio.gitlens
EditorConfig.EditorConfig
esbenp.prettier-vscode
formulahendry.auto-close-tag
formulahendry.auto-rename-tag
formulahendry.code-runner
hashicorp.terraform
hollowtree.vue-snippets
leizongmin.node-module-intellisense
mechatroner.rainbow-csv
mgmcdermott.vscode-language-babel
mikestead.dotenv
MisterJ.vue-volar-extention-pack
ms-vscode.vscode-typescript-next
ms-vsliveshare.vsliveshare
naumovs.color-highlight
octref.vetur
quicktype.quicktype
ritwickdey.LiveServer
rvest.vs-code-prettier-eslint
sdras.vue-vscode-snippets
Shopify.ruby-lsp
sibiraj-s.vscode-scss-formatter
streetsidesoftware.code-spell-checker
stylelint.vscode-stylelint
syler.sass-indented
vayan.haml
vincaslt.highlight-matching-tag
VisualStudioExptTeam.intellicode-api-usage-examples
Vue.volar
Vue.vscode-typescript-vue-plugin
xabikos.JavaScriptSnippets
yzhang.markdown-all-in-one
```

Settings.json
```
{
	"workbench.colorTheme": "Solarized Dark",
	"files.autoSave": "afterDelay",
	"terminal.integrated.fontFamily": "MesloLGS NF",
	"editor.guides.bracketPairs": "active",
	"highlight-matching-tag.styles": {
		"opening": {
			"name": {
				"highlight": "red"
			}
		},
		"closing": {
			"name": {
				"highlight": "blue"
			}
		},
		"inner": {
			"highlight": "purple"
		}
	},
	"explorer.confirmDelete": false,
	"terminal.integrated.enableMultiLinePasteWarning": false,
	"explorer.compactFolders": false,
	"explorer.confirmDragAndDrop": false,
	"javascript.updateImportsOnFileMove.enabled": "always",
	"editor.accessibilitySupport": "off",
	"editor.formatOnSave": true,
	"editor.codeActionsOnSave": {
		"source.fixAll": "explicit",
		"source.fixAll.eslint": "explicit",
		"source.fixAll.stylelint": "explicit"
	},
	//Setting for Prettier
	"prettier.jsxSingleQuote": true,
	"prettier.singleQuote": true,
	"prettier.useTabs": true,
	"prettier.tabWidth": 4,
	"prettier.trailingComma": "es5",
	"prettier.semi": false,
	"prettier.endOfLine": "auto",
	//Setting for Eslint
	"eslint.format.enable": true,
	//Setting for formatter
	"editor.defaultFormatter": "esbenp.prettier-vscode",
	"[javascript]": {
		"editor.defaultFormatter": "dbaeumer.vscode-eslint"
	},
	"[vue]": {
		"editor.defaultFormatter": "Vue.volar"
	},
	"[typescript]": {
		"editor.defaultFormatter": "dbaeumer.vscode-eslint"
	},
	"typescript.preferences.quoteStyle": "single",
	"typescript.tsdk": "node_modules/typescript/lib",
	"git.openRepositoryInParentFolders": "always",
	"prettier.useEditorConfig": false,
	"[json]": {
		"editor.tabSize": 2,
		"editor.insertSpaces": true,
		"editor.detectIndentation": false
	},
	"editor.tokenColorCustomizations": {
		"textMateRules": [
			{
				"scope": "rainbow1",
				"settings": {
					"foreground": "#E6194B"
				}
			},
			{
				"scope": "keyword.rainbow2",
				"settings": {
					"foreground": "#3CB44B"
				}
			},
			{
				"scope": "entity.name.function.rainbow3",
				"settings": {
					"foreground": "#FFE119"
				}
			},
			{
				"scope": "comment.rainbow4",
				"settings": {
					"foreground": "#0082C8"
					//    "fontStyle": "underline"
				}
			},
			{
				"scope": "string.rainbow5",
				"settings": {
					"foreground": "#FABEBE"
				}
			},
			{
				"scope": "variable.parameter.rainbow6",
				"settings": {
					"foreground": "#46F0F0"
					//    "fontStyle": "bold"
				}
			},
			{
				"scope": "constant.numeric.rainbow7",
				"settings": {
					"foreground": "#F032E6"
					//    "fontStyle": "italic"
				}
			},
			{
				"scope": "entity.name.type.rainbow8",
				"settings": {
					"foreground": "#008080"
					//    "fontStyle": "underline"
				}
			},
			{
				"scope": "markup.bold.rainbow9",
				"settings": {
					"foreground": "#F58231"
				}
			},
			{
				"scope": "invalid.rainbow10",
				"settings": {
					"foreground": "#FFFFFF"
				}
			}
		]
	},
	"window.zoomLevel": 1
}

```