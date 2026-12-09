# CloudBilling Manager

Projeto acadêmico: painel para cadastro de contêineres **simulados**, atribuição de custo mensal fictício e documentação PDF. Não cria contêineres reais nem emite cobranças no Google Cloud.

## Tecnologias
HTML, CSS e JavaScript (sem build), Firebase Authentication, Cloud Firestore, Cloud Storage e Firebase Hosting.

## Configuração inicial
1. No [Firebase Console](https://console.firebase.google.com/project/cloudservicepayment/overview), ative **Authentication > Sign-in method > E-mail/senha**.
2. Crie um usuário em **Authentication > Users**.
3. Ative o Firestore. Na coleção `admins`, crie um documento cujo **ID seja o UID** do usuário criado; adicione o campo `email` (string) com o e-mail desse usuário. É esse documento que libera acesso administrativo.
4. Publique as regras de `firestore.rules` no Firestore.
5. Ative o Cloud Storage (pode exigir faturamento Blaze) e publique `storage.rules`. Uploads e obtenção de links exigem administrador; PDFs são limitados a 10 MB. Os links de download usam tokens compartilháveis: quem receber um link pode acessar o arquivo.
6. Hospede usando Firebase CLI: `npm install -g firebase-tools`, `firebase login`, `firebase use cloudservicepayment` (ou `firebase use --add`), `firebase deploy --only hosting,firestore:rules,storage`.
7. Abra o site e entre com e-mail/senha do administrador.
8. Para login Google, ative também o provedor **Google** e inclua os domínios usados pelo Firebase Hosting e pelo GitHub Pages em **Authentication > Settings > Authorized domains**.

**Importante:** credenciais web do Firebase não substituem regras de segurança. Não utilize regras públicas em produção. O cadastro de administradores é deliberadamente manual para impedir autoelevação de permissões.

## Funcionalidades
- Login com restrição a administradores registrados no Firestore;
- Dashboard de contêineres, valores mensais e estatísticas;
- Criar, editar, pesquisar, filtrar, pausar, ativar e excluir contêineres simulados;
- Dados de CPU, memória RAM, disco, imagem e descrição;
- PDF por contêiner com upload/download seguro;
- Relatório CSV exportável e gráfico mensal ilustrativo (projeção de valor mensal atual).

## Limitações didáticas
- Os valores são definidos pelo administrador; não representam a tabela de preços do Google.
- Não há provisionamento de Docker/Cloud Run ou pagamentos reais.
- O histórico financeiro ainda não é registrado como faturamento efetivamente fechado.

## Salvamento e recuperação de PDFs

Os campos do contêiner são salvos antes do anexo. Se o upload falhar, o formulário mantém o ID confirmado: clicar em **Salvar** novamente atualiza o mesmo cadastro. Também é possível cancelar e manter o cadastro sem o novo PDF.

Se o arquivo foi enviado, mas o vínculo no Firestore falhou, a tentativa mantém o caminho do PDF em memória e bloqueia a troca do arquivo. **Salvar** tenta concluir o vínculo sem repetir o upload. **Cancelar** consulta o documento no servidor antes de remover um arquivo não vinculado; se essa consulta falhar, o formulário preserva a tentativa para recuperação. Um PDF que já esteja vinculado não é apagado por causa de uma resposta incerta.

Essa recuperação vale enquanto a página e a sessão permanecem abertas. Recarregar ou encerrar a página durante uma operação pode deixar um anexo órfão; Firestore e Storage não compartilham uma transação. Falhas na remoção do PDF anterior são informadas ao usuário. Uma rotina persistente de reconciliação de anexos é uma melhoria futura.

## Validação e compatibilidade

A interface valida campos e limites antes de gravar. Na leitura, aceita números armazenados como strings por versões antigas e usa sempre o ID real do documento. Cadastros incompatíveis são omitidos das tabelas, dos totais e do CSV com um aviso visível, preservando os documentos originais. Esses documentos precisam ser revisados no Firestore; não são corrigidos automaticamente.

As regras atuais autorizam administradores, mas ainda não validam o esquema dos documentos. A validação no navegador melhora a confiabilidade e não substitui validação nas regras. O endurecimento das regras deve ser acompanhado de testes em emuladores e revisão da compatibilidade com os documentos existentes.

## Verificações locais

Requer Node.js 22 ou superior, sem instalar dependências:

```sh
node --test tests/app.test.cjs
```

Os testes executam o JavaScript da página com DOM e serviços Firebase simulados, incluindo falha de upload, repetição, falha no vínculo, cancelamento, dados incompatíveis e limites de entrada. Também verificam a sintaxe do módulo e a igualdade entre `index.html` e `public/index.html`. Não acessam o projeto Firebase nem substituem testes de integração em emuladores ou navegador.

`public/index.html` é a fonte da interface. Ao editar, copie seu conteúdo para `index.html` antes de publicar no GitHub Pages; o teste detecta divergências.

## Acesso administrativo e mensagens

Autenticação e autorização são etapas distintas. O login Google confirma a identidade; o acesso ao painel exige um documento `admins/{uid}`. O UID deve ser copiado do usuário correspondente em **Authentication > Users**. Criar esse documento é uma operação administrativa no console do projeto, não um cadastro público no site. Não libere escrita pública em `admins` nem remova essa verificação para contornar um erro de acesso.

O painel consulta a autorização no servidor e permite repetir a verificação após uma falha de conexão, inclusive quando a conta já está autenticada. Enquanto verifica o acesso, os dois botões de login permanecem desabilitados.

A interface usa mensagens orientadas ao usuário para credenciais inválidas, bloqueio de popup, conexão e conta sem acesso. Códigos técnicos ficam no console do navegador; instruções de configuração permanecem nesta documentação. O caráter acadêmico continua indicado pelo selo de ambiente de simulação, sem repetir avisos em todas as seções.

Não confunda acesso ao console Firebase com acesso ao aplicativo: a conta que administra o projeto precisa de permissão no projeto Google Cloud; a conta que usa o CloudBilling precisa estar em `admins`. Uma conta pode ter apenas um desses acessos.



## Nexora — gestão empresarial Konoha Soluções

Acesse `comercial.html` pelo menu Gestão comercial. O painel original e seus documentos permanecem intactos. As novas coleções são separadas: nexoraClients, nexoraSystems, nexoraContracts, nexoraInvoices e nexoraExpenses. A publicação exige atualizar as regras: `firebase deploy --only hosting,firestore:rules` (projeto cloudservicepayment). No GitHub Pages, publicar os arquivos da raiz não atualiza as regras do Firestore.

### Uso
1. Cadastre o cliente e o sistema; cadastre o contrato com preço em reais, vigência, dia de vencimento e serviços.
2. Em Cobranças, selecione a competência e clique em Gerar mensalidades. O ID determinístico e a transação evitam duplicação, inclusive de faturas canceladas. Meses parcialmente cobertos geram o valor integral; ajuste a fatura pendente se necessário conforme contrato. O vencimento é limitado ao último dia do mês.
3. Faturas avulsas e recorrentes podem receber link HTTPS de pagamento emitido externamente. O Nexora não cria Pix/boleto nem processa pagamentos. Sem link, a fatura não oferece botão de pagamento. Confirme a baixa manual apenas após verificar o recebimento. Estornar baixa não devolve dinheiro.
4. Financeiro: lance despesas reais. Os custos antigos de infraestrutura aparecem como estimativa separada para não contar despesas duas vezes. O saldo registrado não é lucro contábil.
5. Portal: crie/identifique a conta do cliente no Firebase Authentication e copie o UID para o cadastro do cliente. Um usuário pode ter mais de uma empresa vinculada. Remova o UID para revogar o acesso. O cliente consulta apenas seus registros; regras não permitem escrita nem acesso a custos internos. Teste com dois usuários distintos antes de compartilhar o portal. Não use links de contrato públicos para documentos sigilosos.
6. A fatura impressa é um documento comercial, não boleto registrado, nota fiscal ou comprovante bancário. Nenhuma integração financeira ou módulo de suporte foi adicionado.
7. A página comercial usa leitura do servidor ao entrar e após operações; use Atualizar para obter mudanças externas. Validação de regras e testes em emulador/produção são necessários antes de liberar clientes reais.


### Comprovantes de pagamento
Na área Cobranças, dê baixa somente depois de confirmar o recebimento. Em Comprovantes, filtre por cliente e competência e clique em Emitir recibo. Informe os dados legais do emitente, dados do contratante, período (por padrão o mês da competência), forma de pagamento, serviços abrangidos e, opcionalmente, atividades efetivamente realizadas. O recibo é registrado uma única vez por baixa, com número único e dados congelados no próprio documento nexoraInvoices. Faturas anteriormente quitadas também podem receber recibo. O PDF pode ser baixado pelo administrador e pelo cliente autorizado no portal. A consulta ao servidor antes de cada download impede nova emissão de recibo invalidado. Estornar a baixa remove o recibo ativo; não recolhe PDFs já baixados nem reembolsa dinheiro. Nenhuma regra nova é necessária além das regras comerciais já existentes. Recibo comercial não substitui NFS-e ou comprovante bancário. A biblioteca jsPDF é carregada pelo CDN, como no painel de infraestrutura.


### Lista personalizada de serviços e valores dos contêineres
O editor permite adicionar/remover até 100 itens com nome, descrição e valor em reais. Os valores são armazenados em centavos inteiros no campo `costItems` e o total `price` permanece compatível com o painel financeiro. Cadastros antigos são convertidos em itens ao editar, sem modificar o valor registrado até salvar; campos antigos continuam no documento, mas são ignorados quando a nova lista existe. Relatórios individuais (PDF e impressão), relatório geral e CSV usam a mesma lista. Os dados exibidos no relatório são os cadastrados pelo administrador, não uma verificação dos custos dos fornecedores. Não há necessidade de novas coleções ou regras.


### Recibo de pagamento por contêiner
O botão Comprovante abre a emissão de um recibo comercial: identificação fiscal das partes, datas do período e recebimento, meio de pagamento, serviços com valores e confirmação manual de recebimento integral. Os recibos ficam em nexoraContainerReceipts, são imutáveis e podem ser baixados novamente no histórico do mesmo contêiner. O ID por sistema e período evita duplicação do mesmo período exato. Emissão não altera o financeiro comercial nem gera uma cobrança; se o pagamento também estiver em uma fatura, registre a baixa pelo fluxo existente apenas uma vez. O relatório geral permanece administrativo. Para liberar a coleção publique hosting e firestore:rules. PDF usa jsPDF; se indisponível, há opção de impressão/salvar como PDF. Para corrigir um recibo emitido, é necessário tratamento administrativo próprio (não há cancelamento nesta versão).


Atualização do formulário de comprovante por contêiner: todos os campos de preenchimento são opcionais; documentos/datas fornecidos são validados e os campos em branco são omitidos do PDF e da impressão. A confirmação de recebimento é feita em uma única ação ao emitir, sem caixa obrigatória. Se ambas as datas do período forem preenchidas, mantém-se a deduplicação por período exato; sem período completo, cada abertura do formulário utiliza um identificador avulso estável durante as tentativas de emissão. O valor e o sistema vêm do cadastro. Recomenda-se informar as partes e a data para uma quitação suficientemente identificada.
