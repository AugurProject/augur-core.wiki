## Style

- [Official style guide](http://solidity.readthedocs.io/en/develop/style-guide.html)
- [ConsenSys best practices](https://github.com/ConsenSys/smart-contract-best-practices)
- [Comment Format](https://github.com/ethereum/wiki/wiki/Ethereum-Natural-Specification-Format)

## Tools

### [solium](https://github.com/duaraghav8/Solium)

An extensible linter for solidity.

The rules are documented in [comments at the top of each rule definition file](https://github.com/duaraghav8/Solium/tree/master/lib/rules).

Install with `npm install -g solium`.

## Editor support

### Feature matrix

| Editor       | Syntax highlighting | Linting | Debugging |
| ------------ | :-----------------: | :-----: | :-------: |
| VSCode       | ✅                  | ✅      |           |
| Sublime Text | ✅                  | ✅      |           |
| vim/neovim   | ✅                  | ✅      |           |
| Atom         | ✅                  | ✅      |           |

### VSCode

#### Highlighting and linting

- [vscode-solidity](https://github.com/juanfranblanco/vscode-solidity)
  - [open pull request to add linting](https://github.com/juanfranblanco/vscode-solidity/pull/27)

### Sublime Text

#### Highlighting

- [Ethereum package](https://packagecontrol.io/packages/Ethereum)

#### Linting

- [SublimeLinter-contrib-solium](https://github.com/alexstep/SublimeLinter-contrib-solium) (preferred)
- [Solium Gutter](https://packagecontrol.io/packages/Solium%20Gutter)

### vim/neovim

#### Highlighting

- [vim-solidity](https://github.com/tomlion/vim-solidity)

#### Linting

- [neomake](https://github.com/neomake/neomake)

### Atom

#### Highlighting

- [language-ethereum](https://atom.io/packages/language-ethereum)
  - `apm install language-ethereum`

#### Linting

- [linter-solium](https://github.com/travs/linter-solium)
  - `apm install linter-solium`