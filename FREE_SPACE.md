# Windows Update

Windows Update keeps old updates on your drive.
To cleean up safetly this old files, open a Terminal (or PowerShell) with Administrator rights.
Type the following command, this will show how much space old files are occupying on your disk:
```
DISM /Online /Cleanup-Image /AnalyzeComponentStore
```

The result will be similar to this:
```
Ferramenta de Gerenciamento e Manutenção de Imagens de Implantação
Versão: 10.0.26100.9549

Versão da Imagem: 10.0.26200.9974

[==========================100.0%==========================]

Informações do Repositório de Componentes (WinSxS):

Tamanho do Repositório de Componentes Relatado pelo Windows Explorer : 11.27 GB

Tamanho Real do Repositório de Componentes : 10.47 GB

    Compartilhado com o Windows : 4.56 GB
    Backups e Recursos Desabilitados : 5.90 GB
    Cache e Dados Temporários :  0 bytes

Data da Última Limpeza : 2026-12-01 23:13:58

Número de Pacotes Recuperáveis : 12
Limpeza do Repositório de Componentes Recomendada : Sim

A operação foi concluída com êxito.
```

Type the following command to effectively clean up old files:
```
DISM /Online /Cleanup-Image /StartComponentCleanup
```

The result will be similar to this:
```
Ferramenta de Gerenciamento e Manutenção de Imagens de Implantação
Versão: 10.0.26100.9549

Versão da Imagem: 10.0.26200.9974

[==========================100.0%==========================]
A operação foi concluída com êxito.
```

