# Linux 1 - Navegação no Sistema de Arquivos

## O que é Navegação no Linux?

Navegar no Linux é como **caminhar pela sua casa** - você precisa saber onde está, o que tem ao seu redor, e como ir de um lugar para outro. No Linux, fazemos isso usando comandos no terminal!

## Os 4 Comandos Básicos de Navegação

### 1. PWD - "Onde eu estou?" 📍

O comando `pwd` (Print Working Directory) mostra **onde você está** no sistema de arquivos.

```bash
pwd
# Resultado: /home/seu_usuario
```

É como perguntar: "Em que cômodo da casa eu estou agora?"

### 2. LS - "O que tem aqui?" 👀

O comando `ls` (List) mostra **o que existe** na pasta onde você está.

```bash
ls                    # Mostra arquivos e pastas
ls -l                 # Mostra detalhes (tamanho, data, permissões)
ls -a                 # Mostra arquivos ocultos também
ls -la                # Mostra tudo com detalhes
ls *.txt              # Mostra só arquivos .txt
```

É como olhar ao redor e ver o que tem no cômodo.

### 3. CD - "Vou para outro lugar" 🚶

O comando `cd` (Change Directory) te leva para **outra pasta**.

```bash
cd /home/usuario      # Vai para uma pasta específica
cd ..                 # Volta uma pasta (vai para o "pai")
cd ~                  # Vai para sua pasta pessoal
cd -                  # Volta para onde você estava antes
cd                    # Sem nada = vai para casa (~)
```

É como sair de um cômodo e ir para outro.

### 4. TREE - "Como está organizado?" 🌳

O comando `tree` mostra a **estrutura** das pastas como uma árvore.

```bash
tree                  # Mostra árvore da pasta atual
tree -L 2             # Mostra só 2 níveis
tree -a               # Inclui arquivos ocultos
tree /home/usuario    # Mostra árvore de uma pasta específica
```

É como ter uma planta da casa mostrando todos os cômodos.

## Conceitos Importantes

### Caminhos Absolutos vs Relativos
- **Absoluto**: Caminho completo desde a raiz (`/home/usuario/documentos`)
- **Relativo**: Caminho a partir de onde você está (`documentos/`)

### Símbolos Especiais
- `/` = Raiz do sistema (como o endereço principal)
- `~` = Sua pasta pessoal (como seu quarto)
- `.` = Pasta atual (onde você está agora)
- `..` = Pasta pai (um nível acima)
- `-` = Pasta anterior (onde você estava antes)

---

## EXERCÍCIOS FÁCEIS (1-15)

### 1. Descobrindo Sua Localização
Use o comando `pwd` para descobrir onde você está no sistema.

### 2. Explorando Sua Casa
Use `ls` para ver o que tem na sua pasta pessoal.

### 3. Detalhes do Lugar
Use `ls -l` para ver informações detalhadas dos arquivos da sua pasta.

### 4. Encontrando Arquivos Ocultos
Use `ls -a` para ver todos os arquivos, incluindo os ocultos (que começam com ponto).

### 5. Ir para a Raiz
Use `cd /` para ir para a raiz do sistema, depois use `pwd` para confirmar.

### 6. Voltar para Casa
Depois do exercício anterior, use `cd ~` para voltar para sua pasta pessoal.

### 7. Explorando a Pasta de Usuários
Vá para `/home` e veja que usuários existem no sistema usando `ls`.

### 8. Subindo um Nível
A partir da sua pasta pessoal, use `cd ..` para subir um nível e veja onde chegou.

### 9. Listando com Padrões
Na sua pasta pessoal, use `ls D*` para ver todos os arquivos/pastas que começam com "D".

### 10. Explorando o Sistema
Vá para `/usr` e explore o que tem lá usando `ls`.

### 11. Usando o Tree Básico
Se o comando `tree` estiver disponível, use-o na sua pasta pessoal para ver a estrutura.

### 12. Navegação Direta
Vá direto para `/var/log` usando um comando `cd` com caminho absoluto.

### 13. Voltando com Hífen
Depois do exercício anterior, use `cd -` para voltar onde você estava.

### 14. Explorando Documentos
Se você tem uma pasta "Documents" ou "Documentos", entre nela e explore o conteúdo.

### 15. Caminho Relativo
A partir da sua pasta pessoal, entre na pasta "Desktop" (ou similar) usando caminho relativo.

---

## EXERCÍCIOS MÉDIOS (16-25)

### 16. Mapeamento do Sistema
Crie um "mapa" das principais pastas do sistema visitando `/`, `/home`, `/usr`, `/var` e `/etc`. Anote o que cada uma contém.

### 17. Encontrando Arquivos de Configuração
Vá para `/etc` e encontre 5 arquivos de configuração diferentes. Use `ls *.conf` para ajudar.

### 18. Explorando Logs
Navegue até `/var/log` e encontre os 3 arquivos de log mais recentes usando `ls -lt`.

### 19. Estrutura de Usuário
Compare a estrutura da sua pasta pessoal com a de outro usuário (se existir) em `/home`.

### 20. Busca por Extensões
Na pasta `/usr/bin`, conte quantos arquivos executáveis existem que começam com a letra "g".

### 21. Navegação com Tree Limitado
Use `tree -L 3` em `/usr` para ver até 3 níveis de profundidade da estrutura.

### 22. Análise de Tamanhos
Use `ls -lh` em `/home` para ver os tamanhos das pastas de usuários em formato legível.

### 23. Explorando Temporários
Vá para `/tmp` e veja que tipos de arquivos temporários existem no sistema.

### 24. Permissões de Sistema
Use `ls -la /` para examinar as permissões das pastas principais do sistema.

### 25. Caminho Completo de Navegação
Partindo de `/`, navegue até sua pasta pessoal usando apenas comandos `cd` com caminhos relativos (sem usar `~`).

---

## EXERCÍCIOS DIFÍCEIS (26-30)

### 26. Caça ao Tesouro do Sistema
Encontre:
- O arquivo `passwd` em `/etc`
- A pasta `bin` dentro de `/usr`
- Sua pasta `.bashrc` (arquivo oculto) na sua casa
- O diretório de logs do sistema
- A pasta onde ficam os programas instalados

### 27. Análise Comparativa de Estruturas
Compare e contraste a estrutura de:
- `/usr/local/` vs `/usr/`
- `/bin/` vs `/usr/bin/`
- `/etc/` vs `/home/usuario/.config/` (se existir)

Documente as diferenças que encontrar.

### 28. Script de Navegação Automática
Crie uma sequência de comandos que:
1. Salve sua localização atual
2. Vá para `/var/log`
3. Liste os 5 arquivos mais recentes
4. Vá para `/etc`
5. Procure por arquivos `.conf`
6. Volte para onde começou

### 29. Mapeamento Avançado com Tree
Use o comando `tree` para criar um mapa visual de:
- Sua pasta pessoal (até 2 níveis)
- A pasta `/etc` (só diretórios, até 2 níveis)
- A estrutura de `/usr/share` (até 3 níveis)

### 30. Investigação Forense do Sistema
Você é um "detetive digital"! Investigue:
- Quais são as 10 pastas que ocupam mais espaço em `/usr`?
- Quantos usuários existem no sistema (dica: `/home` e `/etc/passwd`)?
- Quais serviços estão configurados em `/etc/systemd/system/`?
- Que tipos de arquivos de log existem em `/var/log`?

---

## PROJETO FINAL: Explorador de Sistema Linux

Crie um "relatório de exploração" do sistema Linux que inclua:

### Parte 1: Mapeamento Básico
1. **Localização Inicial**: Onde você começou (`pwd`)
2. **Estrutura da Casa**: Como está organizada sua pasta pessoal
3. **Principais Diretórios**: O que existe na raiz do sistema (`/`)

### Parte 2: Investigação Detalhada
1. **Usuários do Sistema**: Quantos e quais existem
2. **Programas Instalados**: Principais programas em `/usr/bin`
3. **Configurações**: Arquivos importantes em `/etc`
4. **Logs do Sistema**: Que informações estão em `/var/log`

### Parte 3: Navegação Eficiente
1. **Atalhos Úteis**: Documente os comandos mais úteis que aprendeu
2. **Caminhos Importantes**: Liste os 10 diretórios mais importantes
3. **Truques de Navegação**: Combinações de comandos que economizam tempo

### Formato do Relatório:
```
=== RELATÓRIO DE EXPLORAÇÃO DO SISTEMA ===
Data: [data atual]
Usuário: [seu usuário]
Sistema: [resultado do 'uname -a']

1. MAPEAMENTO BÁSICO
   Pasta inicial: [resultado do pwd]
   Conteúdo da casa: [resultado do ls ~]
   Estrutura da raiz: [principais pastas em /]

2. INVESTIGAÇÃO
   Total de usuários: [número]
   Usuários ativos: [lista]
   Programas principais: [5 programas em /usr/bin]
   Configurações críticas: [5 arquivos em /etc]

3. NAVEGAÇÃO EFICIENTE
   Comandos mais usados: [lista]
   Atalhos úteis: [combinações]
   Dicas pessoais: [suas descobertas]
```

---

## Dicas para Dominar a Navegação

### 🎯 **Comandos Essenciais para Memorizar**
- `pwd` - sempre saiba onde está
- `ls -la` - veja tudo com detalhes
- `cd ~` - volte para casa rapidamente
- `cd -` - volte onde estava
- `tree -L 2` - veja a estrutura organizada

### 🚀 **Truques de Produtividade**
- Use **TAB** para completar nomes de pastas automaticamente
- Use **↑** (seta para cima) para repetir comandos anteriores
- Combine comandos: `cd /var/log && ls -lt`
- Use aliases para comandos longos

### 🛡️ **Boas Práticas de Segurança**
- Sempre confira onde está com `pwd` antes de executar comandos perigosos
- Use `ls -la` para entender permissões antes de modificar arquivos
- Evite navegar como root (usuário administrador) desnecessariamente
- Mantenha backups de arquivos importantes antes de modificá-los

### 🐛 **Resolução de Problemas Comuns**
- **"Permissão negada"**: Você não tem acesso - use `ls -la` para ver permissões
- **"Arquivo não encontrado"**: Verifique se está na pasta certa com `pwd`
- **"Comando não encontrado"**: O programa pode não estar instalado
- **Lost na estrutura**: Use `cd ~` para voltar para casa e recomeçar

**Lembre-se: A navegação é a base de tudo no Linux! Dominar esses comandos é como aprender a andar - depois fica automático! 🐧✨**
