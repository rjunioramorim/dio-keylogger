# Simulação Educacional de Malwares com Python

> ⚠️ **Aviso:** projeto 100% educacional, executado em ambiente controlado e isolado. Os scripts foram projetados para **não** causar dano, não se propagar, não persistir no sistema e não enviar dados pela rede. Nunca execute técnicas semelhantes em sistemas sem autorização.

Desafio do bootcamp DIO: compreender, na prática, como Ransomware e Keylogger funcionam — e, principalmente, como se defender.

## Estrutura

```
dio-malware-simulado/
├── README.md
├── requirements.txt
├── ransomware_sim.py
├── keylogger_sim.py
├── defesa.md
├── test_files/          # criado automaticamente
└── images/              # capturas de tela (opcional)
```

## 1. Ransomware simulado

O script `ransomware_sim.py`:

- Cria arquivos de teste dentro da pasta `test_files/`;
- Criptografa os arquivos com **Fernet** (AES-128 + HMAC);
- Gera uma mensagem de "resgate" fictícia (`LEIA_ISSO.txt`);
- Permite descriptografar tudo usando a chave gerada.

```bash
pip install cryptography
python ransomware_sim.py
```

Fluxo: opção `1` cria e criptografa, opção `2` descriptografa, opção `3` recria os arquivos de teste.

A chave é salva em `chave.key`. Em um ataque real ela seria exfiltrada — aqui ela fica local justamente para permitir a restauração.

## 2. Keylogger simulado

O script `keylogger_sim.py` usa `pynput` para capturar teclas **apenas durante a execução**, gravando em `log_teclas.txt`.

```bash
pip install pynput
python keylogger_sim.py
```

- Pressione `ESC` para encerrar;
- O log fica no diretório local;
- O "envio por e-mail" é **simulado**: gera um rascunho `.eml` local, sem conexão de rede.

Essa escolha é intencional: o objetivo é entender o conceito de exfiltração, não construir uma ferramenta funcional de coleta.

## 3. Defesa

Veja `defesa.md` para medidas de prevenção: antivírus/EDR, firewall, sandboxing, backups, menor privilégio, conscientização e monitoramento.

## Aprendizados

- Ransomware explora criptografia simétrica e a ausência de backups íntegros;
- Keyloggers se apoiam em APIs de captura de entrada e na falta de controle de execução;
- A defesa combina camadas técnicas e humanas.

## Referências

- [Python Docs](https://docs.python.org/3/)
- [Cryptography – Fernet](https://cryptography.io/)
- [pynput](https://pypi.org/project/pynput/)
- [smtplib](https://docs.python.org/3/library/smtplib.html)
