(for additions to this table, please comment in [#8](https://github.com/Microsoft/vscode-languageserver-protocol/issues/8))

# Language Servers

| Language | Maintainer |Status |
|------|--------|----------|
| C++ | MS |  [VS Code C++ extension] (https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) |
| PowerShell | MS |  [VS Code PowerShell extension] (https://marketplace.visualstudio.com/items?itemName=ms-vscode.PowerShell) |
| JSON | MS | [Bundled with VS Code](https://github.com/Microsoft/vscode/tree/master/extensions/json)|
| Java| ?? | [TypeFox](https://github.com/TypeFox/ls-api/tree/master/io.typefox.lsapi/src/main/java/io/typefox/lsapi)|
| Xtext | Eclipse | [Eclipse Xtext](https://github.com/eclipse/xtext/blob/restructuring/plugins/org.eclipse.xtext.ide/src/org/eclipse/xtext/ide/server/LanguageServerImpl.xtend)|
| Crane PHP| [HvyIndustries](https://github.com/HvyIndustries) | [VS Code Extension](https://marketplace.visualstudio.com/items?itemName=HvyIndustries.crane)|
| PHP| @felixfbecker | work in progress|
| Haxe | @nadako | [VS Code Haxe extension](https://github.com/vshaxe/haxe-languageserver)|

# Linter Servers
 Linter servers implement mostly the diagnostics portion of the protocol.

| Linter | Maintainer |Status |
|------|--------|----------|
| vscode-tslint | MS |   |
| vscode-jshint | MS |   |
| vscode-eslint | MS |   |
| vscode-jscs | MS | |
| vscode-htmlhint| MS | |

# Editors, IDE supporting the Protocol
The following editors/IDEs provide client of the language protocol:
 
| Editor/IDE | Maintainer |Status |
|------|--------|----------|
| VS Code | MS | [vscode](https://code.visualstudio.com)  |
| Eclipse Che | CodeEnvy/TypeFox | [Che](https://github.com/eclipse/che/issues/1287) |

# SDKs
An SDK/libraries support implementing the protocol in a particular language.

| Language | Maintainer |Status |
|------|--------|----------|
| node.js | MS | [vscode-languageserver-node](https://github.com/Microsoft/vscode-languageserver-node)  |
| C# | MS | work in progress by @davwil  |
| Java | TypeFox |  [typefox/ls-api](https://github.com/TypeFox/ls-api/tree/master/io.typefox.lsapi/src/main/java/io/typefox/lsapi) |
| Haxe | | [vscode-languageserver-haxe](https://github.com/vshaxe/vscode-languageserver-haxe)|
