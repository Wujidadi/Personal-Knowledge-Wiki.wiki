## 使 Laravel `resolve` 類別有方法提示

以 `composer require --dev barryvdh/laravel-ide-helper` 指令安裝 Laravel IDE Helper 後，  
再執行 `php artisan ide-helper:meta`

## 以環境變數 `PHP_CS_FIXER_IGNORE_ENV` 執行 PHP CS Fixer 格式化

要加在 run command 裡面，依你的 shell 而定  
例如你用 Bash 就加在 `.bashrc`，用 Zsh 就加在 `.zshrc`

## Node.js 使用 `@` 指代特定路徑

以專案目錄下的 `resources` 為例，在 Workspace 設定檔（`*.code-workspace`）的 `settings` 項加入以下設定：
```json
"path-intellisense.mappings": {
    "@": "${workspaceFolder}/resources"
}
```