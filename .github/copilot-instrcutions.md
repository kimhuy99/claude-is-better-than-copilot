# Copilot Workspace Instructions

## ⚠️ Mandatory Development Checklist

Run all three before every commit — no exceptions:

- [ ] **Lint** — no unused `@using`, variables, or imports; PascalCase public members; `[Parameter]` on all component inputs
- [ ] **Build** — `dotnet build SocOps/SocOps.csproj` must pass with zero errors
- [ ] **Test** — `dotnet test` must pass (when tests exist)

## Project Overview

**Soc Ops** is a Social Bingo icebreaker game — Blazor WebAssembly (.NET 10). Players find people matching prompts on a 5×5 bingo card to get 5 in a row.

## Architecture
