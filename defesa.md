# Medidas de Defesa contra Malwares

## Ransomware

- **Backups 3-2-1** (tres copias, dois meios, uma fora do local) e testes regulares de restauracao.
- **Backups imutaveis/offline** para evitar criptografia das copias.
- **Antivirus/EDR** com protecao comportamental e atualizacoes automaticas.
- **Patch management** para corrigir vulnerabilidades exploradas.
- **Menor privilegio**: nao usar conta de administrador no dia a dia.
- **Segmentacao de rede** para limitar a propagacao lateral.
- **Monitoramento** de alteracoes em massa de arquivos e extensoes suspeitas.

## Keylogger

- **Controle de execucao** (AppLocker, WDAC) para bloquear binarios nao assinados.
- **Antivirus/EDR** com deteccao de ganchos de teclado e processos suspeitos.
- **Firewall de saida** para impedir conexoes nao autorizadas.
- **Sandboxing** de arquivos e aplicativos desconhecidos.
- **Gerenciador de senhas** e MFA reduzem o impacto de credenciais capturadas.
- **Conscientizacao**: phishing e downloads sao as principais portas de entrada.

## Camadas complementares

| Camada | Exemplo |
|---|---|
| Prevencao | patches, menor privilegio, filtro de e-mail |
| Deteccao | EDR, SIEM, alertas de comportamento |
| Resposta | isolamento do host, analise forense, restauracao |
| Recuperacao | backups testados, plano de continuidade |

## Conclusao

Nenhum controle isolado resolve tudo. A defesa eficaz combina tecnologia, processos e pessoas.
