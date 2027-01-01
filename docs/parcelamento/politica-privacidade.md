---
title: Política de Privacidade do Parcelamento
lang: pt
---

# Política de Privacidade do Parcelamento

**Data de vigência:** 7 de novembro de 2026
**Última atualização:** 1º de janeiro de 2027

O Parcelamento é um aplicativo de controle de compras parceladas, a pagar e a receber (cartões de crédito, faturas, carnês, boletos, empréstimos, credores, pessoas, categorias, lembretes e alarmes), desenvolvido por Renato Ferraz ("desenvolvedor", "nós"). Esta Política de Privacidade explica quais dados o app trata, onde ficam e como você pode controlá-los.

Ao usar o Parcelamento, você concorda com as práticas descritas aqui. Se não concordar, não utilize o app.

---

## 1. Resumo rápido

- Seus parcelamentos, parcelas, cartões, faturas, credores, pessoas e categorias ficam **no seu aparelho** e, se você quiser, são sincronizados **pela sua própria conta iCloud** (CloudKit, banco privado). O desenvolvedor **não tem servidor próprio** para esses dados e **não tem acesso** a eles.
- **Não usamos** analytics, rastreamento entre apps, anúncios ou identificador de publicidade.
- A seção **Comunidade** (Feedback, Roadmap e Sobre o desenvolvedor) é **opcional**. Só quando você entra nela com uma conta para votar ou enviar sugestões, alguns dados seus vão para o UAPP, serviço do próprio desenvolvedor (seção 4).
- As assinaturas são vendidas e cobradas pela **Apple**. Não recebemos seus dados de pagamento.
- **Não vendemos nem alugamos** seus dados.

---

## 2. Dados tratados pelo app

### Dados que ficam só no seu aparelho e no seu iCloud

- **Parcelamentos e parcelas:** descrição, valores, datas, número de parcelas, juros, entrada, taxas, situação (paga, a vencer, atrasada) e observações.
- **Cartões e formas de pagamento:** nome, cor, limite e os dias de fechamento e vencimento que você informar. O app **não pede nem guarda** número de cartão, senha ou dados bancários.
- **Credores, pessoas e categorias:** nomes, a foto ou imagem que você escolher e o telefone de contato que você digitar. O app não acessa a sua agenda de contatos.
- **Lembretes e alarmes:** as preferências de aviso de cada parcela e de cada cartão.
- **Arquivos exportados:** as planilhas e os PDFs são gerados no próprio aparelho e só saem dele para onde você decidir enviá-los.

Alguns ajustes ficam **só no aparelho**, fora do iCloud, como indicado na própria tela (por exemplo, a parte da renda que você reserva para compras parceladas).

### Recursos do sistema usados no aparelho

- **Notificações e alarmes:** agendados no próprio sistema (notificações locais do iOS e AlarmKit). Nenhum servidor envia esses avisos.
- **Widgets, Apple Watch, Siri e Atalhos:** leem os mesmos dados no aparelho, por um App Group local, pelo seu iCloud e pela conexão direta entre o iPhone e o relógio.
- **Fotos:** usadas só quando você escolhe uma imagem para um credor ou uma pessoa.
- **Face ID ou código:** se você ligar o bloqueio do app, a verificação é feita pelo sistema. O app nunca recebe os seus dados biométricos.

### Dados enviados ao UAPP (somente se você usar a Comunidade)

- **Ao entrar com uma conta** para votar ou enviar sugestões: nome e e-mail, e o identificador da conta. Esses dados são usados só para isso: mostrar sua sugestão com o seu nome, responder você e manter a sua conta.
- **Ao enviar uma sugestão, um comentário ou um voto:** o texto e as imagens que você anexar.
- **Ao abrir as telas da Comunidade:** o app pede o conteúdo ao servidor do UAPP informando qual é o app e o idioma. Como em qualquer acesso à internet, o servidor recebe o endereço IP da conexão.

Nenhum parcelamento, valor, cartão ou outro dado financeiro vai para o UAPP.

### Dados guardados no seu Google Drive (opcional)

- **Google Drive (opcional):** se você ligar a sincronização com o Google Drive (hoje disponível no Parcelamento para Android), o Parcelamento guarda uma cópia dos seus dados numa pasta oculta do seu próprio Google Drive, reservada ao app (escopo `drive.appdata`). O app não vê nem mexe nos outros arquivos do seu Drive. Esses dados ficam só na sua conta Google; não passam por servidores nossos nem são compartilhados com terceiros. Você pode desligar a sincronização no app e apagar os dados em Google Drive > Configurações > Gerenciar apps. O uso de informações recebidas das APIs do Google segue a [Política de Dados do Usuário dos Serviços de API do Google](https://developers.google.com/terms/api-services-user-data-policy), incluindo os requisitos de uso limitado.

### O que o app NÃO coleta

- Localização, agenda de contatos, dados de saúde, histórico de navegação ou identificador de publicidade.
- Dados bancários, número de cartão ou senhas.
- Não rastreamos você entre apps ou sites.

---

## 3. Onde os dados ficam

- **Armazenamento local:** SwiftData, no armazenamento protegido do iOS, iPadOS e watchOS.
- **Sincronização (opcional):** CloudKit, no **banco privado** da sua conta iCloud. Os dados sincronizados só existem dentro do espaço do seu Apple ID, o mesmo mecanismo usado por apps como Lembretes ou Notas.
- O desenvolvedor não opera, não acessa e não tem meio técnico de acessar o conteúdo do seu banco privado no CloudKit.
- **UAPP:** servidores do desenvolvedor, hospedados pela Supabase, apenas para os dados da Comunidade (seção 2).

---

## 4. Compartilhamento

- **UAPP:** sugestões, comentários e votos publicados no Roadmap podem ser vistos por outras pessoas que usam o app, junto com o nome do autor. Não envie dados sensíveis nesses textos. A conta UAPP também segue a [Política de Privacidade do UAPP](https://uapp.renatoferraz.net/politica-de-privacidade).
- **Apple:** participa do armazenamento (iCloud/CloudKit) e das compras (App Store), regidos pela [Política de Privacidade da Apple](https://www.apple.com/legal/privacy/br/).
- Fora isso, não compartilhamos dados com terceiros. Podemos divulgar informações se exigido por lei ou ordem judicial válida.

---

## 5. Segurança

- Os dados no aparelho seguem a criptografia padrão do iOS, iPadOS e watchOS. O bloqueio com Face ID ou código, nos Ajustes do app, protege o acesso aos seus valores.
- Os dados sincronizados pelo CloudKit seguem a criptografia em trânsito e em repouso da Apple.
- A comunicação com o UAPP usa conexão criptografada (HTTPS).
- Nenhum método de armazenamento é 100% seguro. Proteja sua conta Apple com senha forte e autenticação de dois fatores.

---

## 6. Seus direitos e controle (LGPD)

- **Acesso e correção:** todos os seus dados ficam visíveis e editáveis no próprio app, a qualquer momento.
- **Exportação:** a exportação em planilha ou PDF gera uma cópia dos seus parcelamentos que você pode guardar onde quiser.
- **Exclusão dos dados do app:** apagar os itens dentro do app ou desinstalá-lo remove os dados do aparelho; desligar o iCloud para o app (Ajustes › [seu nome] › iCloud) e apagar os dados dele remove o que está no CloudKit.
- **Exclusão da conta da Comunidade:** com a conta conectada, abra a conta na seção Comunidade dos Ajustes e toque em **Excluir conta**. A conta e os dados dela são apagados. Você também pode só sair da conta. Para apagar sugestões e comentários já enviados, escreva para o e-mail abaixo.
- **Revogar permissões:** fotos, notificações, alarmes e Face ID podem ser desligados a qualquer momento nos Ajustes do sistema.

Pedidos sobre dados pessoais, nos termos da Lei Geral de Proteção de Dados (LGPD, Lei nº 13.709/2018), são atendidos pelo e-mail abaixo, no prazo previsto em lei.

---

## 7. Crianças

O Parcelamento não é direcionado a crianças. É um app de organização financeira pessoal, destinado a adultos.

---

## 8. Alterações nesta política

Podemos atualizar esta Política de Privacidade quando o app ganhar recursos que mudem o tratamento de dados. A data de "Última atualização" no topo será revisada, e alterações relevantes serão comunicadas dentro do app.

---

## 9. Contato

- **E-mail:** [renatodesenv@icloud.com](mailto:renatodesenv@icloud.com)
- **Desenvolvedor:** Renato Ferraz

[English version](en/privacy-policy.md)
