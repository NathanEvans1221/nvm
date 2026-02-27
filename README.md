# 🚀 nvm (Node Version Manager) 指南

使用 **nvm** 輕鬆管理您的 Node.js 環境，支援 Windows 與 WSL2 (Ubuntu)！✨

---

## 🐧 WSL2 (Ubuntu) 安裝指南

在 WSL2 環境下，建議使用 `nvm-sh` 來管理不同版本的 Node.js。

### 1. 系統環境檢查 🔍
```bash
# 檢查 Ubuntu 版本
lsb_release -dc
```

### 2. 更新系統與安裝必要工具 🛠️
```bash
# 更新套件清單與升級系統
sudo apt update && sudo apt upgrade -y

# 安裝 curl 工具
sudo apt-get install curl -y
```

### 3. 安裝 nvm 📥
```bash
# 下載並執行 nvm 安裝指令碼
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
```
> [!TIP]
> 安裝完成後，請**重新開啟終端機**或執行 `source ~/.zshrc` (或 `~/.bashrc`) 以套用新的環境設定。

### 4. 安裝 Node.js 🟢
```bash
# 查看目前已安裝的 Node.js 版本
nvm ls

# 安裝長期支援版 (LTS)
nvm install --lts

# 安裝最新穩定版
nvm install node
```

---

## 🪟 Windows 安裝指南

對於原生 Windows 環境，我們使用 `nvm-windows`。

1. **前往下載頁面** 🔗: [GitHub - nvm-windows Releases](https://github.com/coreybutler/nvm-windows/releases)  
2. **安裝步驟** 📥: 下載 `nvm-setup.zip` 並解壓縮，執行 `nvm-setup.exe` 即可完成安裝。  
3. **重要提醒** ⚠️: 使用時建議以 **系統管理員身份** 執行命令提示字元 (CMD) 或 PowerShell，以確保 `nvm use` 指令能正常切換符號連結。

---

## 🛠️ nvm 基本操作指令

掌握這些常用指令，輕鬆切換開發環境：

| 指令 | 說明 |
| :--- | :--- |
| `nvm version` | 檢查目前的 nvm 版本 |
| `nvm list available` | 查看雲端所有可供安裝的 Node.js 版本 |
| `nvm list` | 列出目前本機已安裝的所有版本 |
| `nvm install <版本號>` | 安裝指定版本的 Node.js |
| `nvm use <版本號>` | 切換並使用指定的 Node.js 版本 |
| `node -v` | 驗證目前使用的 Node.js 版本 |
| `npm -v` | 驗證目前使用的 npm 版本 |

---
💡 **小技巧**：保持 Node.js 環境整潔，讓開發流程更順暢！🎈
