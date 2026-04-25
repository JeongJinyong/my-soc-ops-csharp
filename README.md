🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

<div align="center">

# 🎮 Soc Ops

### Break the ice. Find connections. Win at Bingo.

A modern **Social Bingo game** for in-person events, built with **Blazor WebAssembly** and **.NET 10**.

[🎯 **Play Now**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/) • [📖 **View Lab Guide**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/) • [📚 **Explore Code**](#%EF%B8%8F-what-is-soc-ops)

</div>

---

## ✨ What is Soc Ops?

Soc Ops is a fun, interactive game designed to help people connect at mixers, conferences, and team events. 

**How it works:**
1. 📱 Open the game on your phone or device
2. 🔍 Search the room to find people who match each question
3. ✅ Mark squares on your **5×5 grid** as you connect with others
4. 🏆 Be the first to get **5 in a row** to win!

Perfect for breaking awkward silences, building genuine connections, and making networking fun. 🎉

---

## 🚀 Quick Start

### Prerequisites
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) or higher

### Run Locally

```bash
cd SocOps
dotnet run
```

Game runs on **http://localhost:5166** with instant hot reload.

### Run in GitHub Codespaces (Cloud IDE)

1. **Create your own repo** from this template
2. On GitHub, click **Code** → **Codespaces** → **Create codespace on main**
3. Wait for devcontainer setup, then run:
   ```bash
   cd SocOps
   dotnet run
   ```

### Build for Production

```bash
cd SocOps
dotnet build
```

Automatically deploys to GitHub Pages on push to `main` branch.

---

## 🏗️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | Blazor WebAssembly (C# → WebAssembly) |
| **UI Framework** | .NET 10 with custom CSS utilities |
| **State Management** | Local storage + reactive services |
| **Deployment** | GitHub Pages (automated) |

---

## 📚 Learn & Build

New to this codebase? Follow our **5-part interactive lab guide**:

| Part | Topic | Learn |
|------|-------|-------|
| [**00**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=00-overview) | Overview & Checklist | Project structure & goals |
| [**01**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=01-setup) | Setup & Context Engineering | Configure your dev environment |
| [**02**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=02-design) | Design-First Frontend | Build beautiful UI with AI assistance |
| [**03**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=03-quiz-master) | Custom Quiz Master | Create custom question sets |
| [**04**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=04-multi-agent) | Multi-Agent Development | Orchestrate AI-powered workflows |

📝 **Offline?** Lab guides are also in the [`workshop/`](workshop/) folder.

---

## 🎯 Project Structure

```
SocOps/
├── Components/          # Reusable Blazor components
│   ├── BingoBoard.razor
│   ├── BingoSquare.razor
│   ├── GameScreen.razor
│   └── StartScreen.razor
├── Services/            # Business logic & state
│   ├── BingoGameService.cs
│   └── BingoLogicService.cs
├── Models/              # Data types
│   ├── GameState.cs
│   ├── BingoSquareData.cs
│   └── BingoLine.cs
├── Pages/               # Top-level routes
│   └── Home.razor
└── wwwroot/             # Static assets
    └── css/app.css      # Custom utility classes
```

---

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

- Found a bug? [Open an issue](https://github.com/JeongJinyong/my-soc-ops-csharp/issues)
- Want to add features? Check out the [lab guide](#-learn--build) first
- Have ideas? Discussions welcome

---

## 📋 License

Licensed under the [MIT License](LICENSE). See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community standards.

---

## 🆘 Need Help?

- 📖 [Support Guide](SUPPORT.md)
- 🔐 [Security Info](SECURITY.md)
- 💬 [Code of Conduct](CODE_OF_CONDUCT.md)
