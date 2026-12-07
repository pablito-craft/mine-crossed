# Mine Crossed

Modpack para Minecraft 26.1.2 com NeoForge 26.1.2.130. Atualiza sozinho a cada vez que o jogo é iniciado.

## Instalação automática (Windows)

Com o XMCL 0.75.0 ou mais novo **aberto**, rode no PowerShell:

```powershell
irm https://raw.githubusercontent.com/pablito-craft/mine-crossed/main/install.ps1 -OutFile "$env:TEMP\mine-crossed.ps1"
powershell -ExecutionPolicy Bypass -File "$env:TEMP\mine-crossed.ps1"
```

O XMCL reinicia durante a instalação. Se não houver Java 25, ele baixa o da Mojang.

## Instalação manual (uma vez só)

1. Crie uma instância vazia com Minecraft **26.1.2**, NeoForge **26.1.2.130** e Java **25**.
2. Baixe o [packwiz-installer-bootstrap.jar](https://github.com/packwiz/packwiz-installer-bootstrap/releases/latest) e o [packwiz-installer.jar](https://github.com/packwiz/packwiz-installer/releases/latest) e coloque os dois na pasta da instância.
3. Nas configurações da instância, em inicialização, preencha o comando antes de iniciar:

   ```
   java -jar packwiz-installer-bootstrap.jar --bootstrap-no-update https://raw.githubusercontent.com/pablito-craft/mine-crossed/main/pack.toml
   ```

   Se não houver Java no sistema, troque `java` pelo caminho completo do Java 25 instalado pelo XMCL.
4. Inicie o jogo. Os mods são baixados antes de ele abrir.
