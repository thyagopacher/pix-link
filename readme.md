# pix-link 💠

**QR Code Pix em PHP, direto ao ponto: payload EMV/FEBRABAN + imagem pronta para a web, sem conta bancária e sem burocracia.**

[![Packagist Version](https://img.shields.io/packagist/v/thyago.pacher/pix-link)](https://packagist.org/packages/thyago.pacher/pix-link)
[![Packagist Downloads](https://img.shields.io/packagist/dt/thyago.pacher/pix-link)](https://packagist.org/packages/thyago.pacher/pix-link)
[![PHP](https://img.shields.io/packagist/dependency-v/thyago.pacher/pix-link/php)](https://packagist.org/packages/thyago.pacher/pix-link)
[![License](https://img.shields.io/packagist/l/thyago.pacher/pix-link)](https://packagist.org/packages/thyago.pacher/pix-link)

Precisa cobrar via Pix no seu sistema PHP? Com o **pix-link** você informa chave, recebedor, cidade e valor — e recebe uma tag `<img>` com o QR Code em data URI, pronta para exibir na página. Simples assim.

## ✨ Por que usar?

- **Zero configuração** — sem conta bancária, sem credenciais, sem chamada externa para gerar o QR Code.
- **Padrão EMV/FEBRABAN** — payload Pix montado no formato esperado pelos apps bancários, com CRC16.
- **Pronto para a web** — retorna `<img>` com `src` em data URI (`image/png`), título e dimensões configuráveis.
- **API fluente e legível** — encadeie os métodos e leia o código como uma frase.
- **Payload reutilizável** — precisa só do código Pix copia e cola? Use `PixPayload::gerar()` direto.
- **Testado** — testes unitários com PHPUnit cobrindo payload, CRC16, QR Code e validações.

## 📦 Instalação

Via Composer:

```bash
composer require thyago.pacher/pix-link
```

## 🚀 Uso rápido

```php
<?php

require 'vendor/autoload.php';

use ThyagoPacher\PixLink\PixQrcode;

echo (new PixQrcode)
    ->chavePix('suachave@banco.com')
    ->nomeRecebedor('NOME DO RECEBEDOR')
    ->cidade('CIDADE')
    ->valor(10.50)
    ->gerar(360, 360);
```

Isso imprime uma tag `<img>` com o QR Code Pix em data URI. É só colocar na sua página, checkout, fatura ou tela de cobrança.

> Dica: use nome do recebedor e cidade sem acentos e em maiúsculas, como no exemplo, para evitar problemas de leitura nos apps bancários.

## 🧾 Só o payload (Pix copia e cola)

Se você já tem seu próprio gerador de QR Code, ou quer exibir o código para copiar:

```php
<?php

use ThyagoPacher\PixLink\PixPayload;

$payload = PixPayload::gerar(
    'suachave@banco.com', // chave Pix
    'NOME DO RECEBEDOR',
    'CIDADE',
    10.50,
    'TX12345' // txid (opcional)
);

echo $payload;
```

## ⚙️ Requisitos

- PHP `^8.4`
- `chillerlan/php-qrcode` `^5.0` (instalado automaticamente pelo Composer)

## ✅ Validações

A lib valida os campos obrigatórios e lança exceção com mensagem clara quando algo falta:

- chave Pix obrigatória;
- nome do recebedor obrigatório;
- cidade obrigatória;
- valor maior que zero.

## 🧪 Testes

```bash
composer install
vendor/bin/phpunit --testdox
```

## 🤝 Contribuição

Contribuições são bem-vindas! Abra uma issue contando a ideia ou o problema, ou envie um pull request com testes cobrindo a mudança.

Se esta lib te ajudou, deixe uma ⭐ no repositório — ajuda outros devs a encontrarem o projeto.

## 📄 Licença

MIT. Veja o campo `license` no `composer.json`.

---

Feito por [Thyago Henrique Pacher](https://github.com/thyagopacher) 🇧🇷
