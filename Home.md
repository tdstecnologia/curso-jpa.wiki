Welcome to the curso-jpa wiki!


```#SQL
CREATE TABLE `curso` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `nome` varchar(100) DEFAULT NULL,
  `valor` decimal(10,2) DEFAULT NULL,
  PRIMARY KEY (`id`)
)

 
CREATE TABLE `curso_pessoa` (
  `data_matricula` datetime DEFAULT NULL,
  `pessoa_id` int(11) NOT NULL,
  `curso_id` int(11) NOT NULL,
  PRIMARY KEY (`pessoa_id`,`curso_id`),
  KEY `fk_curso_pessoa_pessoa_idx` (`pessoa_id`),
  KEY `fk_curso_pessoa_curso1_idx` (`curso_id`),
  CONSTRAINT `fk_curso_pessoa_pessoa` FOREIGN KEY (`pessoa_id`) REFERENCES `pessoa` (`id`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  CONSTRAINT `fk_curso_pessoa_curso1` FOREIGN KEY (`curso_id`) REFERENCES `curso` (`id`) ON DELETE NO ACTION ON UPDATE NO ACTION
) 

CREATE TABLE `jogador` (
  `ID` int(11) NOT NULL AUTO_INCREMENT,
  `NOME` varchar(100) DEFAULT NULL,
  `EMAIL` varchar(100) DEFAULT NULL,
  PRIMARY KEY (`ID`)
)

 
CREATE TABLE `pessoa` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `nome` varchar(100) DEFAULT NULL,
  `data_nascimento` datetime DEFAULT NULL,
  `cpf` varchar(11) DEFAULT NULL,
  PRIMARY KEY (`id`)
) 


CREATE TABLE `tb_carro` (
  `ID` int(11) NOT NULL AUTO_INCREMENT,
  `MODELO` varchar(100) DEFAULT NULL,
  PRIMARY KEY (`ID`)
) 
CREATE TABLE `tb_produto` (
  `ID` int(11) NOT NULL AUTO_INCREMENT,
  `NOME` varchar(100) DEFAULT NULL,
  `PRECO` decimal(10,2) DEFAULT NULL,
  PRIMARY KEY (`ID`)
)

CREATE TABLE `tb_semana` (
  `ID` int(11) NOT NULL AUTO_INCREMENT,
  `TEXTO` varchar(100) DEFAULT NULL COMMENT 'Texto default do enum',
  `INDICE` int(11) DEFAULT NULL COMMENT 'Indice default do enum',
  `TEXTO_CUSTOM` varchar(100) DEFAULT NULL COMMENT 'Texto customizado do enum',
  `INDICE_CUSTOM` int(11) DEFAULT NULL COMMENT 'Indice customizado do enum',
  PRIMARY KEY (`ID`)
) 
```