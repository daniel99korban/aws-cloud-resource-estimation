# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 10/09/2025  
**Empresa:** FarmaLife S.A.  
**Responsável:** Daniel Lima Azevedo  

---

## Introdução
Este relatório apresenta a proposta de implementação de serviços em nuvem para a empresa **FarmaLife S.A.**, visando **reduzir custos operacionais e aumentar a eficiência** através da utilização de soluções da Amazon Web Services (AWS). O objetivo do projeto é implementar três serviços estratégicos que impactam diretamente em **processamento, banco de dados e armazenamento**, substituindo infraestruturas locais de alto custo por soluções escaláveis e sob demanda.

---

## Descrição do Projeto

O projeto foi planejado em **3 etapas**, cada uma com foco em uma necessidade crítica da empresa:

### Etapa 1: Amazon EC2 com Auto Scaling
- **Foco da ferramenta:** Computação em nuvem sob demanda.  
- **Descrição de caso de uso:** Substituir servidores físicos utilizados em análises laboratoriais e sistemas internos da empresa por instâncias EC2. O **Auto Scaling** permitirá que a empresa pague apenas pelo uso real, aumentando recursos em períodos de maior demanda (ex.: campanhas de vacinação) e reduzindo em períodos ociosos. Isso elimina gastos com infraestrutura superdimensionada.

---

### Etapa 2: Amazon RDS (Relational Database Service)
- **Foco da ferramenta:** Banco de dados relacional gerenciado.  
- **Descrição de caso de uso:** Migrar os bancos de dados atuais da empresa (como gestão de estoque, prescrição eletrônica e prontuários médicos) para o Amazon RDS. Isso reduzirá custos com licenciamento, manutenção e backup, além de aumentar a disponibilidade e segurança dos dados críticos da operação farmacêutica.

---

### Etapa 3: Amazon S3 (Simple Storage Service)
- **Foco da ferramenta:** Armazenamento seguro, escalável e de baixo custo.  
- **Descrição de caso de uso:** Utilizar o Amazon S3 para armazenar documentos digitalizados, laudos laboratoriais, relatórios de pesquisa e arquivos de backup. O S3 possui custo extremamente reduzido em relação ao armazenamento físico e garante durabilidade dos dados, além de permitir integração com ferramentas de análise de dados no futuro.

---

## Conclusão
A implementação dos serviços da AWS na empresa **FarmaLife S.A.** proporcionará uma **redução significativa de custos com infraestrutura física**, além de trazer **escalabilidade, segurança e agilidade operacional**. Com EC2 + Auto Scaling, RDS e S3, a empresa estará preparada para crescer de forma sustentável e segura, eliminando custos desnecessários com servidores locais e otimizando o uso dos recursos de TI.

Recomenda-se a continuidade da adoção de serviços AWS, explorando futuramente **monitoramento (CloudWatch)** e **segurança (IAM e AWS Organizations)** para garantir governança e eficiência contínua.

---

## Anexos
- Estimativa de custos com EC2 vs servidores físicos.  
- Plano de migração do banco de dados para Amazon RDS.  
- Política de backup e armazenamento no Amazon S3.  

---

**Assinatura do responsável pelo projeto:**  
Daniel Lima Azevedo  
