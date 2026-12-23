# X-ingtg

Núcleo experimental em HTML5, CSS e JavaScript puro, sem dependências externas.

## Recursos
- Interface responsiva em português brasileiro.
- Memória explícita no navegador usando `localStorage`.
- Registro com `registre: sua informação`.
- Busca local de notas por palavras-chave.
- Exportação da memória em JSON.
- Diagnóstico de módulos e propostas de evolução.
- Separação entre diagnóstico e alteração de código.

## Executar
No terminal do Codespaces, execute:

```bash
python3 -m http.server 8000
```

Depois abra a porta 8000.

## Limites reais
Este projeto ainda não é um modelo de linguagem, não treina pesos neurais e não possui conhecimento geral autônomo. A memória é local ao navegador. A ponte de desenvolvimento apenas diagnostica e propõe melhorias; não altera o próprio código. Uma integração futura com um modelo real exige um endpoint e uma política de segurança para credenciais.

## Desenvolvimento seguro
Trabalhe na branch `feature/x-ingtg-core-v1`. Não faça merge em `main` sem revisão e autorização.