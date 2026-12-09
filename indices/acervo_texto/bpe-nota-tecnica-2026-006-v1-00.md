---
id: bpe-nota-tecnica-2026-006-v1-00
titulo: Nota Técnica BP-e 2026.006 v1.00 - Publicada em 07/12/2026
tipo: nota.tecnica
versao: '1.00'
data: '2026-12-07'
documento_fiscal: BP-e
url: https://www.cte.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=41lDzlbw3co=
arquivo_original: fontes/acervo/bpe-nota-tecnica-2026-006-v1-00.pdf
sha256_original: 097082b33fcbc5db50cbb108ba3b53fd18b93d2f5d31950ca27f582721475a18
gerado_por: pipeline/acervo_texto.py
versao_gerador: 3
aviso: 'Texto extraído do PDF (pypdf), página a página. Tabelas podem sair com as colunas embaralhadas: para campos do leiaute, use o texto do pacote de schemas da mesma versão; para o resto, confira no original.'
sha256_corpo: dbab4638aa69f24866611eb8b0da4940e69955f93cce2350d57e971661ad725b
---

## Página 1

Projeto Bilhete de Passagem 
Eletrônico 
 
Nota Técnica 2026.006 – Confirmação do Embarque 
Versão 1.00 dezembro de 2026

## Página 2

Projeto 
Bilhete de Passagem Eletrônico – Confirmação do Embarque 
NT 2026.006 v1.00 
 
 
 
Página 2 / 8 
 
Sumário  
 
Histórico de Alterações / Cronograma ................................ ................................ .................... 3 
1 Introdução ................................ ................................ ................................ ....................... 4 
2 Evento de Confirmação do Embarque ................................ ................................ ............. 5 
3 Evento de Cancelamento da Confirmação do Embarque ................................ ................ 8 
4 Validações do BPe e BPeTA ................................ ................................ ........................... 8

## Página 3

Projeto 
Bilhete de Passagem Eletrônico – Confirmação do Embarque 
NT 2026.006 v1.00 
 
 
 
Página 3 / 8 
 
Histórico de Alterações / Cronograma  
Versão Histórico de atualizações Implantação 
Homologação 
Implantação 
Produção 
1.00 • Criação do evento de confirmação do embarque 
• Criação do evento de cancelamento da confirmação do embarque 
 
02/2027 03/2027

## Página 4

Projeto 
Bilhete de Passagem Eletrônico – Confirmação do Embarque 
NT 2026.006 v1.00 
 
 
 
Página 4 / 8 
 
1 Introdução 
Esta Nota Técnica estabelece as especificações técnicas e regras de negócio para a criação de dois novos eventos 
no âmbito do Bilhete de Passagem Eletrônico (BPe, modelo 63): o Evento de Confirmação do Embarque (tpEvento 
= 110130) e o Evento de Cancelamento da Confirmação d o Embarque (tpEvento = 110131). Essa infraestrutura 
atende às exigências da Reforma Tributária do Consumo (Lei Complementar nº 214), regulamentando o fato 
gerador do Imposto sobre Bens e Serviços (IBS) e da Contribuição Social sobre Bens e Serviços (CBS). 
 
Lógica de Apuração do IBS/CBS e Alterações de Alíquotas 
 
Conforme estabelece a LC nº 214, a emissão do BPe configura pagamento antecipado da prestação do serviço de 
transporte. O fato gerador definitivo consolida-se na efetiva realização da viagem (embarque do passageiro). Nesse 
sentido: 
• Embarque com Mantimento de Alíquotas:  Caso a prestação ocorra nas mesmas condições 
tributárias declaradas na emissão do BPe original, o evento de confirmação do embarque será emitido 
de forma simplificada, sem a necessidade de informar novamente as tags de valores tributários (vBC, 
pIBSUF, vIBSUF, pIBSMun, vIBSMun, pCBS, vCBS). O Fisco considerará como definitivos os valores 
originalmente destacados no bilhete. 
• Embarque com Mudança de Alíquota (Virada de Ano / Alteração Legal):  Caso ocorra alteração 
nas alíquotas vigentes entre a data da venda e a data do embarque efetivo (exemplo: bilhete vendido 
em dezembro/2026 para viagem realizada em janeiro/2027), o emissor deverá preencher 
obrigatoriamente as tags do grupo de valores no e vento (gIBSCBS), ajustando as alíquotas e 
calculando os novos valores devidos para a apuração do IBS e da CBS

## Página 5

Projeto 
Bilhete de Passagem Eletrônico – Confirmação do Embarque 
NT 2026.006 v1.00 
 
 
 
Página 5 / 8 
 
2 Evento de Confirmação do Embarque 
Função: O Evento de Confirmação d o Embarque é gerado pelo emitente do BPe e enviado ao Web Service de 
Eventos. Este evento aceita incrementos, desde que exista apenas um em situação ativo. 
 
Autor do Evento: Emissor do BPe 
 
Tipos de BPe: BPe e BPeTA.  (não aplicável ao BPeTM) 
 
Código do Tipo de Evento: 110130 (Este serviço exige BPe autorizado) 
 
Autorização do Evento: Ambientes de autorização do BPe 
 
Schema: evConfirmacaoEmb.xsd 
  #  Campo Ele Pai Tipo Ocor. Tam. Descrição/Observação 
# evConfirmacaoEmb Raiz detEvento G 1-1  Schema XML de validação do evento de 
110130 
 descEvento E evConfirmacaoEmb C 1-1 24 Texto fixo: “Confirmação do Embarque” 
 nProt E evConfirmacaoEmb N 1-1 15 Número do protocolo de autorização do BPe 
 dhEmbarque E evConfirmacaoEmb D 1-1  Data e hora do embarque com TMZ 
 gIBSCBS G evConfirmacaoEmb - 0-1  Grupo de informações de valores e tributação na 
data do embarque 
Grupo OPCIONAL, todas as tags abaixo fazem 
parte desse grupo, se informada uma das tags, 
todas devem ser informadas. 
 
Devem ser preenchidos quando tributação na data 
do embarque for diferente das originais do BPe 
 vBP E gIBSCBS N 1-1 13v2 Valor do BPe considerado na data de embarque 
(já considerar desconto) 
 vBC E gIBSCBS N 1-1 13v2 Valor da base de cálculo do IBS/CBS na data do 
embarque 
 pIBSUF E gIBSCBS N 1-1 3v2-4 Percentual de alíquota do IBS UF na data de 
embarque 
Se o BPe tiver alguma redução de alíquota, 
informar a aliq efetiva 
 vIBSUF E gIBSCBS N 1-1 13v2 Valor do IBS UF na data de embarque (vBC x 
pIBSUF) 
 pIBSMun E gIBSCBS N 1-1 3v2-4 Percentual de alíquota do IBS Mun na data de 
embarque 
Se o BPe tiver alguma redução de alíquota, 
informar a aliq efetiva 
 vIBSMun E gIBSCBS N 1-1 13v2 Valor do IBS Mun na data de embarque (vBC x 
pIBSMun) 
 pCBS E gIBSCBS N 1-1 3v2-4 Percentual de alíquota da CBS na data de 
embarque 
Se o BPe tiver alguma redução de alíquota, 
informar a aliq efetiva 
 vCBS E gIBSCBS N 1-1 13v2 Valor da CBS na data de embarque (vBC x pCBS) 
 vTotDFe E gIBSCBS N 1-1 13v2 Valor total do BPe com IBS e CBS

## Página 6

Projeto 
Bilhete de Passagem Eletrônico – Confirmação do Embarque 
NT 2026.006 v1.00 
 
 
 
Página 6 / 8 
 
Validação das Regras Específicas do Evento 
# Regra de Validação Aplic cStat Efeito Mensagem 
01 Verificar se a UF da Chave de Acesso difere da UF do Web Service 
 
Obrig. 249 Rej. Rejeição: UF da Chave de 
Acesso diverge da UF 
autorizadora 
02 Verificar se o nSeqEvento é maior que o valor permitido (1-999) Obrig. 636 Rej. Rejeição: O número sequencial 
do evento é maior que o 
permitido 
03 Emitente deve estar habilitado na base de dados para emissão do 
DFe 
Obrig. 203 Rej. Rejeição: Emissor não habilitado 
para emissão de BPe 
04 Verificar se BPe já está cancelado Obrig. 218 Rej. Rejeição: BPe já está cancelado 
na base de dados da SEFAZ   
[nProt:999999999999999][dhCanc: 
AAAA-MM-DDTHH:MM:SS TZD]. 
05 Verificar se BPe está substituído Obrig. 224 Rej. Rejeição: BPe já está substituído 
na base de dados da SEFAZ 
06 Verificar se existe evento de Não Embarque associado ao BPe. Obrig. 1084 Rej. Rejeição: BPe possui evento de 
não embarque associado 
07 Verificar se existe Evento de Confirmação do Embarque em 
situação ativa no ambiente de autorização. 
 
Obrig. 1088 Rej. Rejeição: Já existe confirmação 
do embarque ativa para o BPe 
08 Se informado gIBSCBS: 
 
A alíquota de IBS da UF (pIBSUF) deverá ser: 
• 0,1% para documento com data de emissão no ano de 
2026. (Art. 343 da LC 214/25) 
• 0.05% para documento com data de emissão no ano de 
2027 e 2028. (Art. 344 da LC 214/25) 
• Alíquota de referência ou específica da UF a ser 
publicada para anos posteriores a 2028. 
 
Exceção: verificar o cClassTrib do BPe original, caso utilize algum 
redutor de alíquota, deve ser informada a alíquota efetiva 
considerando a redução 
Obrig. 316 Rej. Rejeição: Alíquota do IBS da UF 
inválida  
09 Se informado gIBSCBS: 
A alíquota de IBS Municipal deverá ser: 
• 0% para documento com data de emissão no ano de 
2026. (Art. 343 da LC 214/25) 
• 0.05% para documento com data de emissão no ano de 
2027 e 2028. (Art. 344 da LC 214/25) 
• Alíquota de referência ou específica do Município a ser 
publicada para anos posteriores a 2028 
 
Exceção: verificar o cClassTrib do BPe original, caso utilize algum 
redutor de alíquota, deve ser informada a alíquota efetiva 
considerando a redução 
Obrig. 321 Rej. Rejeição: Alíquota do IBS do 
Município inválida  
10 Se informado gIBSCBS: 
A alíquota da CBS (tag: pCBS) deve ser igual a alíquota vigente 
para o período conforme legislação. 
Observação: Consultar Tabela de Alíquotas da CBS. 
Exceção: verificar o cClassTrib do BPe original, caso utilize algum 
redutor de alíquota, deve ser informada a alíquota efetiva 
considerando a redução 
Obrig. 326 Rej. Rejeição: Alíquota da CBS 
inválida 
11 Se informado gIBSCBS: 
O valor do IBS (vIBSUF) deverá ser resultante de: 
vIBSUF = vBC x (pIBSUF/100)  
 
Observação: Aceitar uma tolerância de 0,01 a mais ou a menos 
Obrig. 318 Rej. Rejeição: Valor do IBS UF difere 
do calculado 
12 Se informado gIBSCBS: 
O valor do IBS (vIBSMun) deverá ser resultante de: vIBSMun = 
vBC x (pIBSMun/100)  
 
Observação: Aceitar uma tolerância de 0,01 a mais ou a menos 
Obrig. 323 Rej. Rejeição: Valor do IBS Municipal 
difere do calculado 
13 Se informado gIBSCBS: 
 
O valor da CBS (vCBS) deverá ser resultante de: 
vCBS = vBC x (pCBS/100)  
 
Observação: Aceitar uma tolerância de 0,01 a mais ou a menos 
Obrig. 327 Rej. Rejeição: Valor do CBS difere do 
calculado 
14 Se informado gIBSCBS: 
 
Obrig. 365 Rej. Rejeição: Total do DFe inválido

## Página 7

Projeto 
Bilhete de Passagem Eletrônico – Confirmação do Embarque 
NT 2026.006 v1.00 
 
 
 
Página 7 / 8 
 
O total geral do DFe deverá ser INFORMADO com a soma do total 
do BPe + IBS UF + IBS Mun + CBS 
Observação: para efeitos deste evento considerar que vBP já está 
calculado com desconto 
 
Final do Processamento 
 
Se o Evento de Confirmação do Embarque do BPe for homologado o status de retorno deverá ser cStat=135

## Página 8

Projeto 
Bilhete de Passagem Eletrônico – Confirmação do Embarque 
NT 2026.006 v1.00 
 
 
 
Página 8 / 8 
 
3 Evento de Cancelamento da Confirmação do Embarque 
Função: Evento para indicar o cancelamento de um evento de Cancelamento da Confirmação do Embarque nas ocasiões em 
que ocorrer erro na geração do evento. 
Autor do Evento: Emissor do BPe 
 
Código do Tipo de Evento: 110131 (Este evento exige existência do DFe em situação autorizado) 
 
Schema XML: evCancConfirmacaoEmb_v9.99.xsd 
 
#  Campo Ele Pai Tipo Ocor. Tam. Descrição/Observação 
IP01 evCancConfirmacaoEmb G - - - - TAG raiz  
IP02 descEvento E IP01 C 1-1 39 Descrição do Evento: “Cancelamento da 
Confirmação do Embarque”  
IP03 nProt E IP01 N 1-1 15 Informar o número do protocolo de autorização 
do DFe  
IP04 nProtConfirmacaoEmb E IP01 N 1-1 15 Informar o número do protocolo de autorização 
do Evento de Confirmação do Embarque que 
será cancelado  
 
Validação das Regras Específicas do Evento 
# Regra de Validação Aplic. cStat Efeito Mensagem 
01 Verificar se a UF da Chave de Acesso difere da 
UF do Web Service 
 
Obrig
. 
249 Rej. Rejeição: UF da Chave de Acesso diverge da UF 
autorizadora 
02 Verificar se o nSeqEvento é maior que o valor 
permitido (1 a 999) 
Obrig
. 
636 Rej. Rejeição: O número sequencial do evento é 
maior que o permitido 
03 Emitente deve estar habilitado na base de 
dados para emissão do DFe 
Obrig
. 
203 Rej. Rejeição: Emissor não habilitado para emissão 
de BPe 
04 Verificar se número do Protocolo informado 
difere do número do Protocolo do DFe 
Obrig
. 
222 Rej. Rejeição: Protocolo de Autorização de Uso difere 
do cadastrado 
05 Verificar se número do Protocolo do evento a 
ser cancelado existe para o DFe e encontra-se 
na situação autorizado 
Obrig
. 
1002 Rej. Rejeição: Protocolo do evento a ser cancelado 
não existe, não está associado ao DFe ou já está 
cancelado 
 
Final do Processamento 
 
Se o evento de Cancelamento da confirmação do embarque do BPe for homologado o status de retorno deverá ser cStat=135 e 
o evento cancelado passará a condição de anulado. 
4 Validações do BPe e BPeTA 
Autorização de BPe e BPeTA 
Regra de Validação Aplic. cStat Efeito Mensagem 
Se Tipo do BPe = 3 (Substituição): 
- O BPe substituído não pode ter registrado Evento 
de Confirmação do Embarque em situação ativa 
Obrig. 1089 Rej Rejeição: BPe já possui Confirmação do 
Embarque associado 
 
Evento de Cancelamento 
Regra de Validação Aplic. cStat Efeito Mensagem 
Verificar se existe Evento de Confirmação do 
Embarque em situação ativa associado ao BPe 
Obrig. 1089 Rej. Rejeição: BPe já possui Confirmação do 
Embarque associado 
 
Evento de Não Embarque 
Regra de Validação Aplic. cStat Efeito Mensagem 
Verificar se existe Evento de Confirmação do 
embarque em situação ativa associado ao BPe 
Obrig. 1089 Rej. Rejeição: BPe já possui Confirmação do 
Embarque associado
