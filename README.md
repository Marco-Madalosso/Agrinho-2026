# Agrinho-2026

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Descrição do seu projeto">
    <title>TESTE</title>
    
    <!-- Favicon -->
    <link rel="icon" href="assets/img/favicon.ico" type="image/x-icon">
    
    <!-- CSS -->
    <link rel="stylesheet" href="css/style.css">
</head>

<body>
    <!-- Header -->
    <header>
        <nav>
            <h1>Meu Site Teste</h1>
            <ul>
                <li><a href="#sobre">Sobre</a></li>
                <li><a href="#servicos">Serviços</a></li>
                <li><a href="#contato">Contato</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <!-- Hero -->
        <section id="hero" style="background: #0d6efd; color: white; text-align: center; padding: 100px 20px;">
            <h2>Bem-vindo ao Meu Site!</h2>
            <p>Esta é uma página de teste. O site agora deve aparecer.</p>
            <button onclick="alert('Botão funcionando!')">Clique aqui</button>
        </section>

        <!-- Sobre -->
        <section id="sobre" style="padding: 60px 20px;">
            <h2>Sobre Nós</h2>
            <p>Esta é a seção sobre. Aqui você pode colocar sua descrição.</p>
        </section>

        <!-- Serviços -->
        <section id="servicos" style="background: #f8f9fa; padding: 60px 20px;">
            <h2>Nossos Serviços</h2>
            <p>Liste seus serviços aqui...</p>
        </section>

        <!-- Contato -->
        <section id="contato" style="padding: 60px 20px;">
            <h2>Entre em Contato</h2>
            <form>
                <input type="text" placeholder="Seu nome" style="display:block; margin:10px 0; padding:10px; width:300px;"><br>
                <input type="email" placeholder="Seu email" style="display:block; margin:10px 0; padding:10px; width:300px;"><br>
                <button type="submit">Enviar</button>
            </form>
        </section>
    </main>

    <!-- Footer -->
    <footer style="background: #333; color: white; text-align: center; padding: 20px;">
        <p>&copy; 2026 Meu Site Teste - Todos os direitos reservados.</p>
    </footer>

    <script src="js/script.js"></script>
</body>
</html>
