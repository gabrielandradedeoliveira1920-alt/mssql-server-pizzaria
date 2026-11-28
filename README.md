# mssql-server-pizzaria
IF DB_ID(N'pizzaria') IS NULL
BEGIN
    CREATE DATABASE pizzaria;
END;
GO

USE pizzaria;
GO

SET ANSI_NULLS ON;
SET QUOTED_IDENTIFIER ON;
GO

-- 1. cliente
IF OBJECT_ID(N'dbo.cliente', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.cliente (
        id_cliente INT IDENTITY(1,1) NOT NULL,
        nome_completo NVARCHAR(150) NOT NULL,
        observacao NVARCHAR(MAX) NULL,
        cpf_cnpj VARCHAR(18) NULL UNIQUE,
        email VARCHAR(150) NULL,
        data_cadastro DATETIME NOT NULL,
        ativo BIT NOT NULL CONSTRAINT DF_cliente_ativo DEFAULT (1),
        CONSTRAINT PK_cliente PRIMARY KEY CLUSTERED (id_cliente)
    );
END;
GO

-- 2. cliente_telefone
IF OBJECT_ID(N'dbo.cliente_telefone', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.cliente_telefone (
        id_cliente_telefone INT IDENTITY(1,1) NOT NULL,
        id_cliente INT NOT NULL,
        numero VARCHAR(20) NOT NULL,
        principal BIT NOT NULL CONSTRAINT DF_cliente_telefone_principal DEFAULT (0),
        CONSTRAINT PK_cliente_telefone PRIMARY KEY CLUSTERED (id_cliente_telefone)
    );
END;
GO

-- 3. zona_entrega
IF OBJECT_ID(N'dbo.zona_entrega', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.zona_entrega (
        id_zona_entrega INT IDENTITY(1,1) NOT NULL,
        descricao NVARCHAR(100) NOT NULL,
        CONSTRAINT PK_zona_entrega PRIMARY KEY CLUSTERED (id_zona_entrega)
    );
END;
GO

-- 4. bairro
IF OBJECT_ID(N'dbo.bairro', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.bairro (
        id_bairro INT IDENTITY(1,1) NOT NULL,
        id_zona INT NOT NULL,
        nome NVARCHAR(100) NOT NULL,
        taxa_entrega DECIMAL(10,2) NOT NULL CONSTRAINT DF_bairro_taxa_entrega DEFAULT (0.00),
        CONSTRAINT PK_bairro PRIMARY KEY CLUSTERED (id_bairro)
    );
END;
GO

-- 5. endereco
IF OBJECT_ID(N'dbo.endereco', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.endereco (
        id_endereco INT IDENTITY(1,1) NOT NULL,
        id_cliente INT NOT NULL,
        id_bairro INT NOT NULL,
        rua NVARCHAR(150) NOT NULL,
        numero VARCHAR(10) NOT NULL,
        complemento NVARCHAR(100) NULL,
        cep VARCHAR(9) NOT NULL,
        ponto_referencia NVARCHAR(255) NULL,
        principal BIT NOT NULL CONSTRAINT DF_endereco_principal DEFAULT (0),
        CONSTRAINT PK_endereco PRIMARY KEY CLUSTERED (id_endereco)
    );
END;
GO

-- 6. categoria_produto
IF OBJECT_ID(N'dbo.categoria_produto', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.categoria_produto (
        id_categoria_produto INT IDENTITY(1,1) NOT NULL,
        descricao NVARCHAR(100) NOT NULL,
        CONSTRAINT PK_categoria_produto PRIMARY KEY CLUSTERED (id_categoria_produto)
    );
END;
GO

-- 7. produto
IF OBJECT_ID(N'dbo.produto', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.produto (
        id_produto INT IDENTITY(1,1) NOT NULL,
        id_categoria INT NOT NULL,
        nome NVARCHAR(150) NOT NULL,
        preco_base DECIMAL(10,2) NOT NULL CONSTRAINT DF_produto_preco_base DEFAULT (0.00),
        disponivel BIT NOT NULL CONSTRAINT DF_produto_disponivel DEFAULT (1),
        descricao NVARCHAR(MAX) NULL,
        tempo_preparo INT NULL, -- minutos
        criado_em DATETIME NOT NULL,
        atualizado_em DATETIME NULL,
        CONSTRAINT PK_produto PRIMARY KEY CLUSTERED (id_produto)
    );
END;
GO

-- 8. pizza
IF OBJECT_ID(N'dbo.pizza', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.pizza (
        id_pizza INT IDENTITY(1,1) NOT NULL,
        nome NVARCHAR(150) NOT NULL,
        disponivel BIT NOT NULL CONSTRAINT DF_pizza_disponivel DEFAULT (1),
        CONSTRAINT PK_pizza PRIMARY KEY CLUSTERED (id_pizza)
    );
END;
GO

-- 9. tamanho_pizza
IF OBJECT_ID(N'dbo.tamanho_pizza', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.tamanho_pizza (
        id_tamanho_pizza INT IDENTITY(1,1) NOT NULL,
        descricao VARCHAR(50) NOT NULL UNIQUE,
        CONSTRAINT PK_tamanho_pizza PRIMARY KEY CLUSTERED (id_tamanho_pizza)
    );
END;
GO

-- 10. pizza_tamanho
IF OBJECT_ID(N'dbo.pizza_tamanho', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.pizza_tamanho (
        id_pizza_tamanho INT IDENTITY(1,1) NOT NULL,
        id_pizza INT NOT NULL,
        id_tamanho INT NOT NULL,
        preco DECIMAL(10,2) NOT NULL CONSTRAINT DF_pizza_tamanho_preco DEFAULT (0.00),
        CONSTRAINT PK_pizza_tamanho PRIMARY KEY CLUSTERED (id_pizza_tamanho)
    );
END;
GO

-- 11. sabor_pizza
IF OBJECT_ID(N'dbo.sabor_pizza', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.sabor_pizza (
        id_sabor_pizza INT IDENTITY(1,1) NOT NULL,
        nome NVARCHAR(100) NOT NULL,
        preco_base DECIMAL(10,2) NOT NULL CONSTRAINT DF_sabor_pizza_preco_base DEFAULT (0.00),
        CONSTRAINT PK_sabor_pizza PRIMARY KEY CLUSTERED (id_sabor_pizza)
    );
END;
GO

-- 12. pizza_sabor
IF OBJECT_ID(N'dbo.pizza_sabor', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.pizza_sabor (
        id_pizza_sabor INT IDENTITY(1,1) NOT NULL,
        id_sabor INT NOT NULL,
        id_pizza INT NOT NULL,
        CONSTRAINT PK_pizza_sabor PRIMARY KEY CLUSTERED (id_pizza_sabor)
    );
END;
GO

-- 13. borda
IF OBJECT_ID(N'dbo.borda', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.borda (
        id_borda INT IDENTITY(1,1) NOT NULL,
        descricao NVARCHAR(100) NOT NULL,
        valor_adicional DECIMAL(10,2) NOT NULL CONSTRAINT DF_borda_valor_adicional DEFAULT (0.00),
        CONSTRAINT PK_borda PRIMARY KEY CLUSTERED (id_borda)
    );
END;
GO

-- 14. adicional
IF OBJECT_ID(N'dbo.adicional', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.adicional (
        id_adicional INT IDENTITY(1,1) NOT NULL,
        descricao NVARCHAR(100) NOT NULL,
        valor_adicional DECIMAL(10,2) NOT NULL CONSTRAINT DF_adicional_valor_adicional DEFAULT (0.00),
        CONSTRAINT PK_adicional PRIMARY KEY CLUSTERED (id_adicional)
    );
END;
GO

-- 15. promocao
IF OBJECT_ID(N'dbo.promocao', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.promocao (
        id_promocao INT IDENTITY(1,1) NOT NULL,
        descricao NVARCHAR(150) NOT NULL,
        valor_desconto DECIMAL(10,2) NOT NULL,
        data_inicio DATETIME NOT NULL,
        data_fim DATETIME NULL,
        tipo_desconto VARCHAR(20) NOT NULL CONSTRAINT DF_promocao_tipo_desconto DEFAULT ('valor'), -- valor | percentual
        ativo BIT NOT NULL CONSTRAINT DF_promocao_ativo DEFAULT (1),
        CONSTRAINT PK_promocao PRIMARY KEY CLUSTERED (id_promocao)
    );
END;
GO

-- 16. promocao_produto
IF OBJECT_ID(N'dbo.promocao_produto', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.promocao_produto (
        id_promocao_produto INT IDENTITY(1,1) NOT NULL,
        id_produto INT NOT NULL,
        id_promocao INT NOT NULL,
        CONSTRAINT PK_promocao_produto PRIMARY KEY CLUSTERED (id_promocao_produto)
    );
END;
GO

-- 17. ingrediente
IF OBJECT_ID(N'dbo.ingrediente', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.ingrediente (
        id_ingrediente INT IDENTITY(1,1) NOT NULL,
        nome NVARCHAR(100) NOT NULL,
        disponivel BIT NOT NULL CONSTRAINT DF_ingrediente_disponivel DEFAULT (1),
        CONSTRAINT PK_ingrediente PRIMARY KEY CLUSTERED (id_ingrediente)
    );
END;
GO

-- 18. produto_ingrediente
IF OBJECT_ID(N'dbo.produto_ingrediente', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.produto_ingrediente (
        id_produto_ingrediente INT IDENTITY(1,1) NOT NULL,
        id_ingrediente INT NOT NULL,
        quantidade DECIMAL(10,3) NOT NULL,
        id_produto INT NOT NULL,
        CONSTRAINT PK_produto_ingrediente PRIMARY KEY CLUSTERED (id_produto_ingrediente)
    );
END;
GO

-- 19. estoque
IF OBJECT_ID(N'dbo.estoque', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.estoque (
        id_estoque INT IDENTITY(1,1) NOT NULL,
        id_ingrediente INT NOT NULL UNIQUE,
        quantidade_atual DECIMAL(10,3) NOT NULL CONSTRAINT DF_estoque_quantidade_atual DEFAULT (0.000),
        estoque_minimo DECIMAL(10,3) NOT NULL CONSTRAINT DF_estoque_estoque_minimo DEFAULT (0.000), -- alerta de reposicao
        CONSTRAINT PK_estoque PRIMARY KEY CLUSTERED (id_estoque)
    );
END;
GO

-- 20. fornecedor
IF OBJECT_ID(N'dbo.fornecedor', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.fornecedor (
        id_fornecedor INT IDENTITY(1,1) NOT NULL,
        nome NVARCHAR(150) NOT NULL,
        telefone VARCHAR(20) NULL,
        CONSTRAINT PK_fornecedor PRIMARY KEY CLUSTERED (id_fornecedor)
    );
END;
GO

-- 21. compra
IF OBJECT_ID(N'dbo.compra', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.compra (
        id_compra INT IDENTITY(1,1) NOT NULL,
        id_fornecedor INT NOT NULL,
        data_compra DATETIME NOT NULL,
        CONSTRAINT PK_compra PRIMARY KEY CLUSTERED (id_compra)
    );
END;
GO

-- 22. item_compra
IF OBJECT_ID(N'dbo.item_compra', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.item_compra (
        id_item_compra INT IDENTITY(1,1) NOT NULL,
        id_compra INT NOT NULL,
        id_ingrediente INT NOT NULL,
        quantidade DECIMAL(10,3) NOT NULL,
        valor_unitario DECIMAL(10,2) NOT NULL,
        CONSTRAINT PK_item_compra PRIMARY KEY CLUSTERED (id_item_compra)
    );
END;
GO

-- 23. movimentacao_estoque
IF OBJECT_ID(N'dbo.movimentacao_estoque', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.movimentacao_estoque (
        id_movimentacao_estoque INT IDENTITY(1,1) NOT NULL,
        id_estoque INT NOT NULL,
        tipo VARCHAR(20) NOT NULL,
        quantidade DECIMAL(10,3) NOT NULL,
        data_hora DATETIME NOT NULL,
        id_compra INT NULL,
        CONSTRAINT PK_movimentacao_estoque PRIMARY KEY CLUSTERED (id_movimentacao_estoque)
    );
END;
GO

-- 24. cargo
IF OBJECT_ID(N'dbo.cargo', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.cargo (
        [id cargo] INT IDENTITY(1,1) NOT NULL,
        descricao NVARCHAR(100) NOT NULL,
        CONSTRAINT PK_cargo PRIMARY KEY CLUSTERED ([id cargo])
    );
END;
GO

-- 25. funcionario
IF OBJECT_ID(N'dbo.funcionario', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.funcionario (
        [id funcionario] INT IDENTITY(1,1) NOT NULL,
        nome NVARCHAR(150) NOT NULL,
        [id cargo] INT NOT NULL,
        cpf VARCHAR(14) NULL UNIQUE,
        telefone VARCHAR(20) NULL,
        data_admissao DATE NULL,
        ativo BIT NOT NULL CONSTRAINT DF_funcionario_ativo DEFAULT (1),
        CONSTRAINT PK_funcionario PRIMARY KEY CLUSTERED ([id funcionario])
    );
END;
GO

-- 26. perfil_acesso
IF OBJECT_ID(N'dbo.perfil_acesso', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.perfil_acesso (
        [id perfil] INT IDENTITY(1,1) NOT NULL,
        descricao NVARCHAR(50) NOT NULL,
        CONSTRAINT PK_perfil_acesso PRIMARY KEY CLUSTERED ([id perfil])
    );
END;
GO

-- 27. usuario_sistema
IF OBJECT_ID(N'dbo.usuario_sistema', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.usuario_sistema (
        [id usuario] INT IDENTITY(1,1) NOT NULL,
        [id funcionario] INT NOT NULL,
        login VARCHAR(50) NOT NULL UNIQUE,
        senha VARCHAR(255) NOT NULL,
        [id perfil] INT NOT NULL,
        ativo BIT NOT NULL CONSTRAINT DF_usuario_sistema_ativo DEFAULT (1),
        ultimo_acesso DATETIME NULL,
        CONSTRAINT PK_usuario_sistema PRIMARY KEY CLUSTERED ([id usuario])
    );
END;
GO

-- 28. permissao
IF OBJECT_ID(N'dbo.permissao', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.permissao (
        id_permissao INT IDENTITY(1,1) NOT NULL,
        codigo VARCHAR(50) NOT NULL UNIQUE, -- ex: pedido.cancelar
        descricao NVARCHAR(150) NOT NULL,
        CONSTRAINT PK_permissao PRIMARY KEY CLUSTERED (id_permissao)
    );
END;
GO

-- 29. perfil_permissao
IF OBJECT_ID(N'dbo.perfil_permissao', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.perfil_permissao (
        id_perfil_permissao INT IDENTITY(1,1) NOT NULL,
        id_perfil INT NOT NULL,
        id_permissao INT NOT NULL,
        CONSTRAINT PK_perfil_permissao PRIMARY KEY CLUSTERED (id_perfil_permissao)
    );
END;
GO

-- 30. caixa
IF OBJECT_ID(N'dbo.caixa', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.caixa (
        id_caixa INT IDENTITY(1,1) NOT NULL,
        id_funcionario INT NOT NULL, -- responsavel pelo turno
        data_abertura DATETIME NOT NULL,
        data_fechamento DATETIME NULL,
        valor_abertura DECIMAL(10,2) NOT NULL,
        valor_fechamento DECIMAL(10,2) NULL,
        valor_sistema DECIMAL(10,2) NULL, -- total apurado pelo sistema no fechamento
        observacao NVARCHAR(MAX) NULL,
        CONSTRAINT PK_caixa PRIMARY KEY CLUSTERED (id_caixa)
    );
END;
GO

-- 31. caixa_movimento
IF OBJECT_ID(N'dbo.caixa_movimento', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.caixa_movimento (
        id_caixa_movimento INT IDENTITY(1,1) NOT NULL,
        tipo VARCHAR(20) NOT NULL, -- sangria | suprimento | entrada | saida
        valor DECIMAL(10,2) NOT NULL,
        descricao NVARCHAR(255) NULL,
        data_hora DATETIME NOT NULL,
        id_caixa INT NOT NULL,
        CONSTRAINT PK_caixa_movimento PRIMARY KEY CLUSTERED (id_caixa_movimento)
    );
END;
GO

-- 32. mesa
IF OBJECT_ID(N'dbo.mesa', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.mesa (
        [id mesa] INT IDENTITY(1,1) NOT NULL,
        [numero mesa] VARCHAR(10) NOT NULL UNIQUE,
        status VARCHAR(20) NOT NULL CONSTRAINT DF_mesa_status DEFAULT ('livre'), -- livre | ocupada | reservada | inativa
        CONSTRAINT PK_mesa PRIMARY KEY CLUSTERED ([id mesa])
    );
END;
GO

-- 33. status_pedido
IF OBJECT_ID(N'dbo.status_pedido', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.status_pedido (
        [id status] INT IDENTITY(1,1) NOT NULL,
        descricao NVARCHAR(100) NOT NULL,
        CONSTRAINT PK_status_pedido PRIMARY KEY CLUSTERED ([id status])
    );
END;
GO

-- 34. pedido
IF OBJECT_ID(N'dbo.pedido', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.pedido (
        [id pedido] INT IDENTITY(1,1) NOT NULL,
        [id cliente] INT NOT NULL,
        [id mesa] INT NULL, -- nulo para pedidos de delivery
        [tipo pedido] VARCHAR(20) NOT NULL,
        [data hora] DATETIME NOT NULL,
        [valor total] DECIMAL(10,2) NOT NULL,
        [id promocao] INT NULL,
        numero_pedido VARCHAR(20) NOT NULL UNIQUE, -- codigo visivel ao cliente
        id_endereco INT NULL, -- destino do delivery; nulo em consumo no local
        id_funcionario INT NULL, -- quem registrou o pedido
        subtotal DECIMAL(10,2) NOT NULL CONSTRAINT DF_pedido_subtotal DEFAULT (0.00),
        valor_desconto DECIMAL(10,2) NOT NULL CONSTRAINT DF_pedido_valor_desconto DEFAULT (0.00),
        taxa_entrega DECIMAL(10,2) NOT NULL CONSTRAINT DF_pedido_taxa_entrega DEFAULT (0.00),
        criado_em DATETIME NOT NULL,
        atualizado_em DATETIME NULL,
        CONSTRAINT PK_pedido PRIMARY KEY CLUSTERED ([id pedido])
    );
END;
GO

-- 35. historico_status
IF OBJECT_ID(N'dbo.historico_status', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.historico_status (
        [id historico] INT IDENTITY(1,1) NOT NULL,
        [id pedido] INT NOT NULL,
        [id status] INT NOT NULL,
        [data hora] DATETIME NOT NULL,
        CONSTRAINT PK_historico_status PRIMARY KEY CLUSTERED ([id historico])
    );
END;
GO

-- 36. item_pedido
IF OBJECT_ID(N'dbo.item_pedido', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.item_pedido (
        [id item pedido] INT IDENTITY(1,1) NOT NULL,
        [id pedido] INT NOT NULL,
        [id produto] INT NULL, -- nulo quando o item e uma pizza
        quantidade INT NOT NULL,
        [valor unitario] DECIMAL(10,2) NOT NULL,
        [id pizza] INT NULL,
        CONSTRAINT PK_item_pedido PRIMARY KEY CLUSTERED ([id item pedido])
    );
END;
GO

-- 37. pizza_pedido
IF OBJECT_ID(N'dbo.pizza_pedido', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.pizza_pedido (
        [id pizza pedido] INT IDENTITY(1,1) NOT NULL,
        [id item pedido] INT NOT NULL,
        [id tamanho] INT NOT NULL,
        [id borda] INT NULL,
        [observacao preparo] NVARCHAR(255) NULL,
        CONSTRAINT PK_pizza_pedido PRIMARY KEY CLUSTERED ([id pizza pedido])
    );
END;
GO

-- 38. pizza_pedido_sabor
IF OBJECT_ID(N'dbo.pizza_pedido_sabor', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.pizza_pedido_sabor (
        [id pizza pedido sabor] INT IDENTITY(1,1) NOT NULL,
        [id sabor] INT NOT NULL,
        [id pizza pedido] INT NOT NULL,
        CONSTRAINT PK_pizza_pedido_sabor PRIMARY KEY CLUSTERED ([id pizza pedido sabor])
    );
END;
GO

-- 39. item_pedido_adicional
IF OBJECT_ID(N'dbo.item_pedido_adicional', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.item_pedido_adicional (
        [id item adiconal] INT IDENTITY(1,1) NOT NULL,
        [id item pedido] INT NOT NULL,
        [id adicional] INT NOT NULL,
        quantidade INT NOT NULL CONSTRAINT DF_item_pedido_adicional_quantidade DEFAULT (1),
        CONSTRAINT PK_item_pedido_adicional PRIMARY KEY CLUSTERED ([id item adiconal])
    );
END;
GO

-- 40. observacao_pedido
IF OBJECT_ID(N'dbo.observacao_pedido', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.observacao_pedido (
        [id observacao] INT IDENTITY(1,1) NOT NULL,
        [id pedido] INT NOT NULL,
        descricao NVARCHAR(MAX) NOT NULL,
        CONSTRAINT PK_observacao_pedido PRIMARY KEY CLUSTERED ([id observacao])
    );
END;
GO

-- 41. motoboy
IF OBJECT_ID(N'dbo.motoboy', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.motoboy (
        [id motoboy] INT IDENTITY(1,1) NOT NULL,
        nome NVARCHAR(150) NOT NULL,
        telefone VARCHAR(20) NULL,
        [tipo vinculo] VARCHAR(30) NOT NULL,
        veiculo NVARCHAR(50) NULL,
        placa VARCHAR(10) NULL,
        ativo BIT NOT NULL CONSTRAINT DF_motoboy_ativo DEFAULT (1),
        CONSTRAINT PK_motoboy PRIMARY KEY CLUSTERED ([id motoboy])
    );
END;
GO

-- 42. entrega
IF OBJECT_ID(N'dbo.entrega', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.entrega (
        [id entrega] INT IDENTITY(1,1) NOT NULL,
        [id pedido] INT NOT NULL,
        [id motoboy] INT NULL,
        [horario saida] DATETIME NULL,
        [horario retorno] DATETIME NULL,
        [estimativa tempo] INT NULL, -- minutos
        id_endereco INT NOT NULL, -- destino real da entrega
        taxa_entrega DECIMAL(10,2) NOT NULL CONSTRAINT DF_entrega_taxa_entrega DEFAULT (0.00),
        status VARCHAR(20) NOT NULL CONSTRAINT DF_entrega_status DEFAULT ('pendente'),
        criado_em DATETIME NOT NULL,
        observacao NVARCHAR(255) NULL,
        CONSTRAINT PK_entrega PRIMARY KEY CLUSTERED ([id entrega])
    );
END;
GO

-- 43. escala_motoboy
IF OBJECT_ID(N'dbo.escala_motoboy', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.escala_motoboy (
        [id escala] INT IDENTITY(1,1) NOT NULL,
        [id motoboy] INT NOT NULL,
        [data escala] DATE NOT NULL,
        CONSTRAINT PK_escala_motoboy PRIMARY KEY CLUSTERED ([id escala])
    );
END;
GO

-- 44. rota_entrega
IF OBJECT_ID(N'dbo.rota_entrega', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.rota_entrega (
        [id rota] INT IDENTITY(1,1) NOT NULL,
        [id entrega] INT NOT NULL,
        observacao NVARCHAR(255) NULL,
        CONSTRAINT PK_rota_entrega PRIMARY KEY CLUSTERED ([id rota])
    );
END;
GO

-- 45. comissao_motoboy
IF OBJECT_ID(N'dbo.comissao_motoboy', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.comissao_motoboy (
        [id comissao] INT IDENTITY(1,1) NOT NULL,
        [id motoboy] INT NOT NULL,
        valor DECIMAL(10,2) NOT NULL,
        [data referencia] DATE NOT NULL,
        CONSTRAINT PK_comissao_motoboy PRIMARY KEY CLUSTERED ([id comissao])
    );
END;
GO

-- 46. forma_pagamento
IF OBJECT_ID(N'dbo.forma_pagamento', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.forma_pagamento (
        [id forma pagamento] INT IDENTITY(1,1) NOT NULL,
        descricao NVARCHAR(50) NOT NULL,
        CONSTRAINT PK_forma_pagamento PRIMARY KEY CLUSTERED ([id forma pagamento])
    );
END;
GO

-- 47. pagamento
IF OBJECT_ID(N'dbo.pagamento', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.pagamento (
        [id pagamento] INT IDENTITY(1,1) NOT NULL,
        [id pedido] INT NOT NULL,
        [id forma pagamento] INT NOT NULL,
        valor DECIMAL(10,2) NOT NULL,
        data_hora DATETIME NOT NULL,
        status VARCHAR(20) NOT NULL CONSTRAINT DF_pagamento_status DEFAULT ('pendente'),
        id_caixa INT NULL, -- caixa/turno onde o recebimento foi lancado
        CONSTRAINT PK_pagamento PRIMARY KEY CLUSTERED ([id pagamento])
    );
END;
GO

-- 48. bandeira
IF OBJECT_ID(N'dbo.bandeira', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.bandeira (
        [id bandeira] INT IDENTITY(1,1) NOT NULL,
        nome NVARCHAR(50) NOT NULL,
        CONSTRAINT PK_bandeira PRIMARY KEY CLUSTERED ([id bandeira])
    );
END;
GO

-- 49. pagamento_cartao
IF OBJECT_ID(N'dbo.pagamento_cartao', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.pagamento_cartao (
        [id pagamento] INT NOT NULL,
        [id bandeira] INT NOT NULL,
        [tipo cartao] VARCHAR(20) NOT NULL,
        CONSTRAINT PK_pagamento_cartao PRIMARY KEY CLUSTERED ([id pagamento])
    );
END;
GO

-- 50. pagamento_pix
IF OBJECT_ID(N'dbo.pagamento_pix', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.pagamento_pix (
        [id pagamento] INT NOT NULL,
        [codigo transacao] VARCHAR(100) NOT NULL,
        CONSTRAINT PK_pagamento_pix PRIMARY KEY CLUSTERED ([id pagamento])
    );
END;
GO

-- 51. troco
IF OBJECT_ID(N'dbo.troco', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.troco (
        [id troco] INT IDENTITY(1,1) NOT NULL,
        [id pagamento] INT NOT NULL,
        [troco para] DECIMAL(10,2) NOT NULL,
        CONSTRAINT PK_troco PRIMARY KEY CLUSTERED ([id troco])
    );
END;
GO

-- 52. auditoria_cancelamento
IF OBJECT_ID(N'dbo.auditoria_cancelamento', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.auditoria_cancelamento (
        [id auditoria] INT IDENTITY(1,1) NOT NULL,
        [id pedido] INT NOT NULL,
        [id funcionario] INT NOT NULL,
        justificativa NVARCHAR(MAX) NOT NULL,
        [data hora] DATETIME NOT NULL,
        CONSTRAINT PK_auditoria_cancelamento PRIMARY KEY CLUSTERED ([id auditoria])
    );
END;
GO

-- 53. historico_preco
IF OBJECT_ID(N'dbo.historico_preco', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.historico_preco (
        id_historico INT IDENTITY(1,1) NOT NULL,
        id_produto INT NOT NULL,
        preco_anterior DECIMAL(10,2) NULL,
        preco_novo DECIMAL(10,2) NOT NULL,
        data_alteracao DATETIME NOT NULL,
        id_funcionario INT NULL,
        id_pizza INT NULL, -- quando a alteracao e de preco de pizza
        CONSTRAINT PK_historico_preco PRIMARY KEY CLUSTERED (id_historico)
    );
END;
GO

-- 54. avaliacao_pedido
IF OBJECT_ID(N'dbo.avaliacao_pedido', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.avaliacao_pedido (
        id_avaliacao INT IDENTITY(1,1) NOT NULL,
        id_pedido INT NOT NULL UNIQUE,
        id_cliente INT NOT NULL,
        nota INT NOT NULL, -- 1 a 5
        comentario NVARCHAR(MAX) NULL,
        data_hora DATETIME NOT NULL,
        CONSTRAINT PK_avaliacao_pedido PRIMARY KEY CLUSTERED (id_avaliacao)
    );
END;
GO

-- =============================================
-- CHAVES ESTRANGEIRAS (FOREIGN KEYS)
-- =============================================
IF OBJECT_ID(N'dbo.FK_cliente_telefone_cliente', N'F') IS NULL
    ALTER TABLE dbo.cliente_telefone ADD CONSTRAINT FK_cliente_telefone_cliente
        FOREIGN KEY (id_cliente) REFERENCES dbo.cliente (id_cliente) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_endereco_cliente', N'F') IS NULL
    ALTER TABLE dbo.endereco ADD CONSTRAINT FK_endereco_cliente
        FOREIGN KEY (id_cliente) REFERENCES dbo.cliente (id_cliente) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_endereco_bairro', N'F') IS NULL
    ALTER TABLE dbo.endereco ADD CONSTRAINT FK_endereco_bairro
        FOREIGN KEY (id_bairro) REFERENCES dbo.bairro (id_bairro) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_bairro_zona_entrega', N'F') IS NULL
    ALTER TABLE dbo.bairro ADD CONSTRAINT FK_bairro_zona_entrega
        FOREIGN KEY (id_zona) REFERENCES dbo.zona_entrega (id_zona_entrega) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_produto_categoria_produto', N'F') IS NULL
    ALTER TABLE dbo.produto ADD CONSTRAINT FK_produto_categoria_produto
        FOREIGN KEY (id_categoria) REFERENCES dbo.categoria_produto (id_categoria_produto) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pizza_tamanho_pizza', N'F') IS NULL
    ALTER TABLE dbo.pizza_tamanho ADD CONSTRAINT FK_pizza_tamanho_pizza
        FOREIGN KEY (id_pizza) REFERENCES dbo.pizza (id_pizza) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pizza_tamanho_tamanho_pizza', N'F') IS NULL
    ALTER TABLE dbo.pizza_tamanho ADD CONSTRAINT FK_pizza_tamanho_tamanho_pizza
        FOREIGN KEY (id_tamanho) REFERENCES dbo.tamanho_pizza (id_tamanho_pizza) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pizza_sabor_sabor_pizza', N'F') IS NULL
    ALTER TABLE dbo.pizza_sabor ADD CONSTRAINT FK_pizza_sabor_sabor_pizza
        FOREIGN KEY (id_sabor) REFERENCES dbo.sabor_pizza (id_sabor_pizza) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pizza_sabor_pizza', N'F') IS NULL
    ALTER TABLE dbo.pizza_sabor ADD CONSTRAINT FK_pizza_sabor_pizza
        FOREIGN KEY (id_pizza) REFERENCES dbo.pizza (id_pizza) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_promocao_produto_produto', N'F') IS NULL
    ALTER TABLE dbo.promocao_produto ADD CONSTRAINT FK_promocao_produto_produto
        FOREIGN KEY (id_produto) REFERENCES dbo.produto (id_produto) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_promocao_produto_promocao', N'F') IS NULL
    ALTER TABLE dbo.promocao_produto ADD CONSTRAINT FK_promocao_produto_promocao
        FOREIGN KEY (id_promocao) REFERENCES dbo.promocao (id_promocao) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_produto_ingrediente_ingrediente', N'F') IS NULL
    ALTER TABLE dbo.produto_ingrediente ADD CONSTRAINT FK_produto_ingrediente_ingrediente
        FOREIGN KEY (id_ingrediente) REFERENCES dbo.ingrediente (id_ingrediente) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_produto_ingrediente_produto', N'F') IS NULL
    ALTER TABLE dbo.produto_ingrediente ADD CONSTRAINT FK_produto_ingrediente_produto
        FOREIGN KEY (id_produto) REFERENCES dbo.produto (id_produto) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_estoque_ingrediente', N'F') IS NULL
    ALTER TABLE dbo.estoque ADD CONSTRAINT FK_estoque_ingrediente
        FOREIGN KEY (id_ingrediente) REFERENCES dbo.ingrediente (id_ingrediente) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_movimentacao_estoque_estoque', N'F') IS NULL
    ALTER TABLE dbo.movimentacao_estoque ADD CONSTRAINT FK_movimentacao_estoque_estoque
        FOREIGN KEY (id_estoque) REFERENCES dbo.estoque (id_estoque) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_movimentacao_estoque_compra', N'F') IS NULL
    ALTER TABLE dbo.movimentacao_estoque ADD CONSTRAINT FK_movimentacao_estoque_compra
        FOREIGN KEY (id_compra) REFERENCES dbo.compra (id_compra) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_compra_fornecedor', N'F') IS NULL
    ALTER TABLE dbo.compra ADD CONSTRAINT FK_compra_fornecedor
        FOREIGN KEY (id_fornecedor) REFERENCES dbo.fornecedor (id_fornecedor) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_item_compra_compra', N'F') IS NULL
    ALTER TABLE dbo.item_compra ADD CONSTRAINT FK_item_compra_compra
        FOREIGN KEY (id_compra) REFERENCES dbo.compra (id_compra) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_item_compra_ingrediente', N'F') IS NULL
    ALTER TABLE dbo.item_compra ADD CONSTRAINT FK_item_compra_ingrediente
        FOREIGN KEY (id_ingrediente) REFERENCES dbo.ingrediente (id_ingrediente) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_funcionario_cargo', N'F') IS NULL
    ALTER TABLE dbo.funcionario ADD CONSTRAINT FK_funcionario_cargo
        FOREIGN KEY ([id cargo]) REFERENCES dbo.cargo ([id cargo]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_usuario_sistema_funcionario', N'F') IS NULL
    ALTER TABLE dbo.usuario_sistema ADD CONSTRAINT FK_usuario_sistema_funcionario
        FOREIGN KEY ([id funcionario]) REFERENCES dbo.funcionario ([id funcionario]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_usuario_sistema_perfil_acesso', N'F') IS NULL
    ALTER TABLE dbo.usuario_sistema ADD CONSTRAINT FK_usuario_sistema_perfil_acesso
        FOREIGN KEY ([id perfil]) REFERENCES dbo.perfil_acesso ([id perfil]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_perfil_permissao_perfil_acesso', N'F') IS NULL
    ALTER TABLE dbo.perfil_permissao ADD CONSTRAINT FK_perfil_permissao_perfil_acesso
        FOREIGN KEY (id_perfil) REFERENCES dbo.perfil_acesso ([id perfil]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_perfil_permissao_permissao', N'F') IS NULL
    ALTER TABLE dbo.perfil_permissao ADD CONSTRAINT FK_perfil_permissao_permissao
        FOREIGN KEY (id_permissao) REFERENCES dbo.permissao (id_permissao) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_caixa_funcionario', N'F') IS NULL
    ALTER TABLE dbo.caixa ADD CONSTRAINT FK_caixa_funcionario
        FOREIGN KEY (id_funcionario) REFERENCES dbo.funcionario ([id funcionario]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_caixa_movimento_caixa', N'F') IS NULL
    ALTER TABLE dbo.caixa_movimento ADD CONSTRAINT FK_caixa_movimento_caixa
        FOREIGN KEY (id_caixa) REFERENCES dbo.caixa (id_caixa) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pedido_cliente', N'F') IS NULL
    ALTER TABLE dbo.pedido ADD CONSTRAINT FK_pedido_cliente
        FOREIGN KEY ([id cliente]) REFERENCES dbo.cliente (id_cliente) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pedido_mesa', N'F') IS NULL
    ALTER TABLE dbo.pedido ADD CONSTRAINT FK_pedido_mesa
        FOREIGN KEY ([id mesa]) REFERENCES dbo.mesa ([id mesa]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pedido_promocao', N'F') IS NULL
    ALTER TABLE dbo.pedido ADD CONSTRAINT FK_pedido_promocao
        FOREIGN KEY ([id promocao]) REFERENCES dbo.promocao (id_promocao) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pedido_endereco', N'F') IS NULL
    ALTER TABLE dbo.pedido ADD CONSTRAINT FK_pedido_endereco
        FOREIGN KEY (id_endereco) REFERENCES dbo.endereco (id_endereco) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pedido_funcionario', N'F') IS NULL
    ALTER TABLE dbo.pedido ADD CONSTRAINT FK_pedido_funcionario
        FOREIGN KEY (id_funcionario) REFERENCES dbo.funcionario ([id funcionario]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_historico_status_pedido', N'F') IS NULL
    ALTER TABLE dbo.historico_status ADD CONSTRAINT FK_historico_status_pedido
        FOREIGN KEY ([id pedido]) REFERENCES dbo.pedido ([id pedido]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_historico_status_status_pedido', N'F') IS NULL
    ALTER TABLE dbo.historico_status ADD CONSTRAINT FK_historico_status_status_pedido
        FOREIGN KEY ([id status]) REFERENCES dbo.status_pedido ([id status]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_item_pedido_pedido', N'F') IS NULL
    ALTER TABLE dbo.item_pedido ADD CONSTRAINT FK_item_pedido_pedido
        FOREIGN KEY ([id pedido]) REFERENCES dbo.pedido ([id pedido]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_item_pedido_produto', N'F') IS NULL
    ALTER TABLE dbo.item_pedido ADD CONSTRAINT FK_item_pedido_produto
        FOREIGN KEY ([id produto]) REFERENCES dbo.produto (id_produto) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_item_pedido_pizza', N'F') IS NULL
    ALTER TABLE dbo.item_pedido ADD CONSTRAINT FK_item_pedido_pizza
        FOREIGN KEY ([id pizza]) REFERENCES dbo.pizza (id_pizza) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pizza_pedido_item_pedido', N'F') IS NULL
    ALTER TABLE dbo.pizza_pedido ADD CONSTRAINT FK_pizza_pedido_item_pedido
        FOREIGN KEY ([id item pedido]) REFERENCES dbo.item_pedido ([id item pedido]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pizza_pedido_tamanho_pizza', N'F') IS NULL
    ALTER TABLE dbo.pizza_pedido ADD CONSTRAINT FK_pizza_pedido_tamanho_pizza
        FOREIGN KEY ([id tamanho]) REFERENCES dbo.tamanho_pizza (id_tamanho_pizza) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pizza_pedido_borda', N'F') IS NULL
    ALTER TABLE dbo.pizza_pedido ADD CONSTRAINT FK_pizza_pedido_borda
        FOREIGN KEY ([id borda]) REFERENCES dbo.borda (id_borda) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pizza_pedido_sabor_sabor_pizza', N'F') IS NULL
    ALTER TABLE dbo.pizza_pedido_sabor ADD CONSTRAINT FK_pizza_pedido_sabor_sabor_pizza
        FOREIGN KEY ([id sabor]) REFERENCES dbo.sabor_pizza (id_sabor_pizza) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pizza_pedido_sabor_pizza_pedido', N'F') IS NULL
    ALTER TABLE dbo.pizza_pedido_sabor ADD CONSTRAINT FK_pizza_pedido_sabor_pizza_pedido
        FOREIGN KEY ([id pizza pedido]) REFERENCES dbo.pizza_pedido ([id pizza pedido]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_item_pedido_adicional_item_pedido', N'F') IS NULL
    ALTER TABLE dbo.item_pedido_adicional ADD CONSTRAINT FK_item_pedido_adicional_item_pedido
        FOREIGN KEY ([id item pedido]) REFERENCES dbo.item_pedido ([id item pedido]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_item_pedido_adicional_adicional', N'F') IS NULL
    ALTER TABLE dbo.item_pedido_adicional ADD CONSTRAINT FK_item_pedido_adicional_adicional
        FOREIGN KEY ([id adicional]) REFERENCES dbo.adicional (id_adicional) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_observacao_pedido_pedido', N'F') IS NULL
    ALTER TABLE dbo.observacao_pedido ADD CONSTRAINT FK_observacao_pedido_pedido
        FOREIGN KEY ([id pedido]) REFERENCES dbo.pedido ([id pedido]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_entrega_pedido', N'F') IS NULL
    ALTER TABLE dbo.entrega ADD CONSTRAINT FK_entrega_pedido
        FOREIGN KEY ([id pedido]) REFERENCES dbo.pedido ([id pedido]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_entrega_motoboy', N'F') IS NULL
    ALTER TABLE dbo.entrega ADD CONSTRAINT FK_entrega_motoboy
        FOREIGN KEY ([id motoboy]) REFERENCES dbo.motoboy ([id motoboy]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_entrega_endereco', N'F') IS NULL
    ALTER TABLE dbo.entrega ADD CONSTRAINT FK_entrega_endereco
        FOREIGN KEY (id_endereco) REFERENCES dbo.endereco (id_endereco) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_escala_motoboy_motoboy', N'F') IS NULL
    ALTER TABLE dbo.escala_motoboy ADD CONSTRAINT FK_escala_motoboy_motoboy
        FOREIGN KEY ([id motoboy]) REFERENCES dbo.motoboy ([id motoboy]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_rota_entrega_entrega', N'F') IS NULL
    ALTER TABLE dbo.rota_entrega ADD CONSTRAINT FK_rota_entrega_entrega
        FOREIGN KEY ([id entrega]) REFERENCES dbo.entrega ([id entrega]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_comissao_motoboy_motoboy', N'F') IS NULL
    ALTER TABLE dbo.comissao_motoboy ADD CONSTRAINT FK_comissao_motoboy_motoboy
        FOREIGN KEY ([id motoboy]) REFERENCES dbo.motoboy ([id motoboy]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pagamento_pedido', N'F') IS NULL
    ALTER TABLE dbo.pagamento ADD CONSTRAINT FK_pagamento_pedido
        FOREIGN KEY ([id pedido]) REFERENCES dbo.pedido ([id pedido]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pagamento_forma_pagamento', N'F') IS NULL
    ALTER TABLE dbo.pagamento ADD CONSTRAINT FK_pagamento_forma_pagamento
        FOREIGN KEY ([id forma pagamento]) REFERENCES dbo.forma_pagamento ([id forma pagamento]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pagamento_caixa', N'F') IS NULL
    ALTER TABLE dbo.pagamento ADD CONSTRAINT FK_pagamento_caixa
        FOREIGN KEY (id_caixa) REFERENCES dbo.caixa (id_caixa) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pagamento_cartao_pagamento', N'F') IS NULL
    ALTER TABLE dbo.pagamento_cartao ADD CONSTRAINT FK_pagamento_cartao_pagamento
        FOREIGN KEY ([id pagamento]) REFERENCES dbo.pagamento ([id pagamento]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pagamento_cartao_bandeira', N'F') IS NULL
    ALTER TABLE dbo.pagamento_cartao ADD CONSTRAINT FK_pagamento_cartao_bandeira
        FOREIGN KEY ([id bandeira]) REFERENCES dbo.bandeira ([id bandeira]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_pagamento_pix_pagamento', N'F') IS NULL
    ALTER TABLE dbo.pagamento_pix ADD CONSTRAINT FK_pagamento_pix_pagamento
        FOREIGN KEY ([id pagamento]) REFERENCES dbo.pagamento ([id pagamento]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_troco_pagamento', N'F') IS NULL
    ALTER TABLE dbo.troco ADD CONSTRAINT FK_troco_pagamento
        FOREIGN KEY ([id pagamento]) REFERENCES dbo.pagamento ([id pagamento]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_auditoria_cancelamento_pedido', N'F') IS NULL
    ALTER TABLE dbo.auditoria_cancelamento ADD CONSTRAINT FK_auditoria_cancelamento_pedido
        FOREIGN KEY ([id pedido]) REFERENCES dbo.pedido ([id pedido]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_auditoria_cancelamento_funcionario', N'F') IS NULL
    ALTER TABLE dbo.auditoria_cancelamento ADD CONSTRAINT FK_auditoria_cancelamento_funcionario
        FOREIGN KEY ([id funcionario]) REFERENCES dbo.funcionario ([id funcionario]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_historico_preco_produto', N'F') IS NULL
    ALTER TABLE dbo.historico_preco ADD CONSTRAINT FK_historico_preco_produto
        FOREIGN KEY (id_produto) REFERENCES dbo.produto (id_produto) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_historico_preco_funcionario', N'F') IS NULL
    ALTER TABLE dbo.historico_preco ADD CONSTRAINT FK_historico_preco_funcionario
        FOREIGN KEY (id_funcionario) REFERENCES dbo.funcionario ([id funcionario]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_historico_preco_pizza', N'F') IS NULL
    ALTER TABLE dbo.historico_preco ADD CONSTRAINT FK_historico_preco_pizza
        FOREIGN KEY (id_pizza) REFERENCES dbo.pizza (id_pizza) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_avaliacao_pedido_pedido', N'F') IS NULL
    ALTER TABLE dbo.avaliacao_pedido ADD CONSTRAINT FK_avaliacao_pedido_pedido
        FOREIGN KEY (id_pedido) REFERENCES dbo.pedido ([id pedido]) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

IF OBJECT_ID(N'dbo.FK_avaliacao_pedido_cliente', N'F') IS NULL
    ALTER TABLE dbo.avaliacao_pedido ADD CONSTRAINT FK_avaliacao_pedido_cliente
        FOREIGN KEY (id_cliente) REFERENCES dbo.cliente (id_cliente) ON UPDATE NO ACTION ON DELETE NO ACTION;
GO

USE pizzaria;
GO

SET ANSI_NULLS ON;
SET QUOTED_IDENTIFIER ON;
GO

-- Zonas e bairros
INSERT INTO dbo.zona_entrega (descricao) VALUES
(N'Zona Leste'),
(N'Zona Sul');

INSERT INTO dbo.bairro (id_zona, nome, taxa_entrega) VALUES
(1, N'Cidade Tiradentes', 8.00),
(1, N'Itaquera', 10.00),
(2, N'Vila Mariana', 12.00);

-- Clientes, telefones e enderecos
INSERT INTO dbo.cliente (nome_completo, observacao, cpf_cnpj, email, data_cadastro, ativo) VALUES
(N'Ana Beatriz Souza', N'Prefere entrega no portao', '123.456.789-01', 'ana.souza@email.com', GETDATE(), 1),
(N'Carlos Eduardo Lima', NULL, '987.654.321-02', 'carlos.lima@email.com', GETDATE(), 1);

INSERT INTO dbo.cliente_telefone (id_cliente, numero, principal) VALUES
(1, '11988887777', 1),
(2, '11977776666', 1);

INSERT INTO dbo.endereco (id_cliente, id_bairro, rua, numero, complemento, cep, ponto_referencia, principal) VALUES
(1, 1, N'Rua Inácio Monteiro', '450', N'Apto 12', '08470-000', N'Proximo a praca', 1),
(2, 2, N'Av. José Pinheiro Borges', '1200', NULL, '08220-000', N'Em frente ao ponto', 1);

-- Categorias, produtos e pizzas
INSERT INTO dbo.categoria_produto (descricao) VALUES
(N'Bebidas'),
(N'Sobremesas');

INSERT INTO dbo.produto (id_categoria, nome, preco_base, disponivel, descricao, tempo_preparo, criado_em) VALUES
(1, N'Refrigerante Cola 2L', 14.00, 1, N'Garrafa 2 litros gelada', 2, GETDATE()),
(1, N'Suco Natural Laranja 500ml', 9.50, 1, N'Feito na hora', 5, GETDATE()),
(2, N'Pizza Broto Doce Brigadeiro', 28.00, 1, N'Chocolate granulado', 15, GETDATE());

INSERT INTO dbo.pizza (nome, disponivel) VALUES
(N'Calabresa Tradicional', 1),
(N'Margherita Especial', 1),
(N'Frango com Catupiry', 1);

INSERT INTO dbo.tamanho_pizza (descricao) VALUES
(N'Broto'),
(N'Media'),
(N'Grande');

INSERT INTO dbo.pizza_tamanho (id_pizza, id_tamanho, preco) VALUES
(1, 1, 32.00), (1, 2, 44.00), (1, 3, 56.00),
(2, 1, 34.00), (2, 2, 46.00), (2, 3, 58.00),
(3, 1, 36.00), (3, 2, 48.00), (3, 3, 62.00);

INSERT INTO dbo.sabor_pizza (nome, preco_base) VALUES
(N'Calabresa', 44.00),
(N'Margherita', 46.00),
(N'Frango com Catupiry', 48.00);

INSERT INTO dbo.pizza_sabor (id_sabor, id_pizza) VALUES
(1, 1),
(2, 2),
(3, 3);

INSERT INTO dbo.borda (descricao, valor_adicional) VALUES
(N'Sem borda', 0.00),
(N'Catupiry', 8.00),
(N'Cheddar', 8.00);

INSERT INTO dbo.adicional (descricao, valor_adicional) VALUES
(N'Bacon extra', 6.00),
(N'Azeitona preta', 4.50);

-- Cargo, funcionario, mesa, status e forma de pagamento
INSERT INTO dbo.cargo (descricao) VALUES
(N'Atendente'),
(N'Gerente');

INSERT INTO dbo.funcionario (nome, [id cargo], cpf, telefone, data_admissao, ativo) VALUES
(N'Marcos Oliveira', 1, '111.222.333-44', '11966665555', '2025-02-01', 1),
(N'Fernanda Costa', 2, '555.666.777-88', '11955554444', '2024-06-15', 1);

INSERT INTO dbo.mesa ([numero mesa], status) VALUES
(N'01', N'livre'),
(N'02', N'ocupada');

INSERT INTO dbo.status_pedido (descricao) VALUES
(N'Recebido'),
(N'Em preparo'),
(N'Saiu para entrega'),
(N'Entregue'),
(N'Cancelado');

INSERT INTO dbo.forma_pagamento (descricao) VALUES
(N'Pix'),
(N'Cartao'),
(N'Dinheiro');

-- Pedido, itens e pagamento
INSERT INTO dbo.pedido (
    [id cliente], [id mesa], [tipo pedido], [data hora], [valor total],
    [id promocao], numero_pedido, id_endereco, id_funcionario,
    subtotal, valor_desconto, taxa_entrega, criado_em
) VALUES (
    1, NULL, N'delivery', GETDATE(), 64.00,
    NULL, N'PED-2026-0001', 1, 1,
    56.00, 0.00, 8.00, GETDATE()
);

DECLARE @id_pedido_criado INT = SCOPE_IDENTITY();

INSERT INTO dbo.historico_status ([id pedido], [id status], [data hora]) VALUES
(@id_pedido_criado, 1, GETDATE());

INSERT INTO dbo.item_pedido ([id pedido], [id produto], quantidade, [valor unitario], [id pizza]) VALUES
(@id_pedido_criado, NULL, 1, 56.00, 1);

DECLARE @id_item_criado INT = SCOPE_IDENTITY();

INSERT INTO dbo.pizza_pedido ([id item pedido], [id tamanho], [id borda], [observacao preparo]) VALUES
(@id_item_criado, 3, 1, N'Bem assada');

DECLARE @id_pizza_pedido_criado INT = SCOPE_IDENTITY();

INSERT INTO dbo.pizza_pedido_sabor ([id sabor], [id pizza pedido]) VALUES
(1, @id_pizza_pedido_criado);

INSERT INTO dbo.pagamento ([id pedido], [id forma pagamento], valor, data_hora, status, id_caixa) VALUES
(@id_pedido_criado, 1, 64.00, GETDATE(), N'pago', NULL);
GO

USE pizzaria;
GO

-- A) Filtro por campo e ordenacao alfabetica
SELECT id_cliente, nome_completo, email, ativo
FROM dbo.cliente
WHERE ativo = 1
ORDER BY nome_completo ASC;

-- B) Busca parcial com LIKE e comparacao numerica
SELECT id_produto, nome, preco_base, disponivel
FROM dbo.produto
WHERE nome LIKE N'%Refrigerante%'
  AND preco_base > 5.00
ORDER BY preco_base DESC;

-- C) JOIN entre pedidos, clientes, bairros e status atual
SELECT
    p.numero_pedido,
    p.[tipo pedido],
    c.nome_completo AS cliente,
    b.nome AS bairro,
    p.subtotal,
    p.taxa_entrega,
    p.[valor total],
    p.[data hora]
FROM dbo.pedido p
INNER JOIN dbo.cliente c ON c.id_cliente = p.[id cliente]
LEFT JOIN dbo.endereco e ON e.id_endereco = p.id_endereco
LEFT JOIN dbo.bairro b ON b.id_bairro = e.id_bairro
ORDER BY p.[data hora] DESC;

-- D) Agregacao (GROUP BY / SUM / COUNT) de faturamento por forma de pagamento
SELECT
    fp.descricao AS forma_pagamento,
    COUNT(pg.[id pagamento]) AS qtd_pagamentos,
    SUM(pg.valor) AS total_recebido
FROM dbo.pagamento pg
INNER JOIN dbo.forma_pagamento fp ON fp.[id forma pagamento] = pg.[id forma pagamento]
WHERE pg.status = N'pago'
GROUP BY fp.descricao
ORDER BY total_recebido DESC;
GO

USE pizzaria;
GO

-- Atualizar taxa de entrega de um bairro
UPDATE dbo.bairro
SET taxa_entrega = 9.50
WHERE nome = N'Cidade Tiradentes';

-- Reajustar preco base de um produto e registrar data de atualizacao
UPDATE dbo.produto
SET preco_base = 15.00,
    atualizado_em = GETDATE()
WHERE nome = N'Refrigerante Cola 2L';

-- Marcar uma mesa como ocupada
UPDATE dbo.mesa
SET status = N'ocupada'
WHERE [numero mesa] = N'01';
GO

USE pizzaria;
GO

BEGIN TRANSACTION;

-- Exemplo: remover um item especifico de pedido antes de fechar
DELETE FROM dbo.pizza_pedido_sabor
WHERE [id pizza pedido] IN (
    SELECT [id pizza pedido]
    FROM dbo.pizza_pedido
    WHERE [id item pedido] = 999999 -- ajuste para o ID desejado
);

-- Confira antes de efetivar:
-- COMMIT TRANSACTION;
-- Se quiser desfazer:
ROLLBACK TRANSACTION;
GO

USE pizzaria;
GO

CREATE OR ALTER VIEW dbo.vw_resumo_pedidos
AS
SELECT
    p.[id pedido] AS id_pedido,
    p.numero_pedido,
    c.nome_completo AS cliente,
    p.[tipo pedido] AS tipo_pedido,
    p.subtotal,
    p.valor_desconto,
    p.taxa_entrega,
    p.[valor total] AS valor_total,
    p.[data hora] AS data_hora
FROM dbo.pedido p
INNER JOIN dbo.cliente c ON c.id_cliente = p.[id cliente];
GO

SELECT * FROM dbo.vw_resumo_pedidos;
GO

USE pizzaria;
GO

CREATE OR ALTER FUNCTION dbo.fn_calcular_total_pedido (
    @subtotal DECIMAL(10,2),
    @desconto DECIMAL(10,2),
    @taxa_entrega DECIMAL(10,2)
)
RETURNS DECIMAL(10,2)
AS
BEGIN
    DECLARE @total DECIMAL(10,2);
    SET @total = ISNULL(@subtotal, 0) - ISNULL(@desconto, 0) + ISNULL(@taxa_entrega, 0);
    IF @total < 0 SET @total = 0;
    RETURN @total;
END;
GO

SELECT dbo.fn_calcular_total_pedido(56.00, 5.00, 8.00) AS total_calculado;
GO

USE pizzaria;
GO

CREATE OR ALTER PROCEDURE dbo.sp_registrar_status_pedido
    @id_pedido INT,
    @id_status INT
AS
BEGIN
    SET NOCOUNT ON;

    IF NOT EXISTS (SELECT 1 FROM dbo.pedido WHERE [id pedido] = @id_pedido)
    BEGIN
        THROW 50001, 'Pedido nao encontrado.', 1;
    END;

    IF NOT EXISTS (SELECT 1 FROM dbo.status_pedido WHERE [id status] = @id_status)
    BEGIN
        THROW 50002, 'Status nao encontrado.', 1;
    END;

    INSERT INTO dbo.historico_status ([id pedido], [id status], [data hora])
    VALUES (@id_pedido, @id_status, GETDATE());

    UPDATE dbo.pedido
    SET atualizado_em = GETDATE()
    WHERE [id pedido] = @id_pedido;
END;
GO

-- Exemplo de execucao:
-- EXEC dbo.sp_registrar_status_pedido @id_pedido = 1, @id_status = 2;
GO

USE pizzaria;
GO

CREATE OR ALTER TRIGGER dbo.trg_produto_auditoria_preco
ON dbo.produto
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;

    IF UPDATE(preco_base)
    BEGIN
        INSERT INTO dbo.historico_preco (
            id_produto, preco_anterior, preco_novo, data_alteracao, id_funcionario, id_pizza
        )
        SELECT
            i.id_produto,
            d.preco_base,
            i.preco_base,
            GETDATE(),
            NULL,
            NULL
        FROM inserted i
        INNER JOIN deleted d ON d.id_produto = i.id_produto
        WHERE ISNULL(d.preco_base, -1) <> ISNULL(i.preco_base, -1);
    END;
END;
GO
