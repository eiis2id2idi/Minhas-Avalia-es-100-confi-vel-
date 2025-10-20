
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Discord - Minhas Avaliações</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap');

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: #36393f;
            min-height: 100vh;
            padding: 40px 20px;
            position: relative;
            overflow-x: hidden;
        }

        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at 20% 50%, rgba(114, 137, 218, 0.15) 0%, transparent 50%),
                        radial-gradient(circle at 80% 80%, rgba(114, 137, 218, 0.15) 0%, transparent 50%);
            pointer-events: none;
            z-index: 0;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            position: relative;
            z-index: 1;
        }

        .header {
            text-align: center;
            color: white;
            margin-bottom: 50px;
            animation: fadeInDown 0.8s ease;
            background: #2f3136;
            padding: 40px;
            border-radius: 25px;
            box-shadow: 0 8px 32px rgba(0,0,0,0.3);
            position: relative;
            overflow: hidden;
        }

        .header::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(114, 137, 218, 0.1) 0%, transparent 70%);
            animation: rotate 20s linear infinite;
        }

        @keyframes rotate {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        .discord-icon {
            font-size: 4em;
            margin-bottom: 15px;
            filter: drop-shadow(0 4px 10px rgba(114, 137, 218, 0.5));
        }

        .header h1 {
            font-size: 2.8em;
            margin-bottom: 10px;
            font-weight: 700;
            letter-spacing: -1px;
            position: relative;
            z-index: 1;
        }

        .header .subtitle {
            font-size: 1.3em;
            opacity: 0.85;
            font-weight: 400;
            margin-bottom: 8px;
            position: relative;
            z-index: 1;
        }

        .by-lukazin {
            display: inline-block;
            background: linear-gradient(135deg, #7289da 0%, #5865f2 100%);
            color: white;
            padding: 8px 20px;
            border-radius: 20px;
            font-size: 0.9em;
            font-weight: 600;
            margin-top: 10px;
            box-shadow: 0 4px 15px rgba(114, 137, 218, 0.4);
            position: relative;
            z-index: 1;
        }

        .decorative-icons {
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            pointer-events: none;
            z-index: 0;
        }

        .dec-icon {
            position: absolute;
            font-size: 2em;
            opacity: 0.1;
            animation: float 15s infinite ease-in-out;
        }

        .dec-icon:nth-child(1) { top: 10%; left: 5%; animation-delay: 0s; }
        .dec-icon:nth-child(2) { top: 15%; right: 8%; animation-delay: 2s; }
        .dec-icon:nth-child(3) { bottom: 15%; left: 10%; animation-delay: 4s; }
        .dec-icon:nth-child(4) { bottom: 10%; right: 5%; animation-delay: 6s; }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
        }

        .stats {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin-bottom: 50px;
            flex-wrap: wrap;
        }

        .stat-card {
            background: #2f3136;
            padding: 30px 45px;
            border-radius: 20px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.3);
            text-align: center;
            animation: fadeInUp 0.8s ease;
            transition: transform 0.3s ease;
            border: 2px solid #40444b;
        }

        .stat-card:hover {
            transform: translateY(-5px);
            border-color: #7289da;
        }

        .stat-number {
            font-size: 2.5em;
            font-weight: 700;
            color: #7289da;
            display: block;
        }

        .stat-label {
            color: #b9bbbe;
            margin-top: 8px;
            font-size: 0.95em;
            font-weight: 500;
        }

        .add-review-section {
            background: #2f3136;
            padding: 35px;
            border-radius: 20px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.3);
            margin-bottom: 50px;
            animation: fadeIn 1s ease;
            border: 2px solid #40444b;
        }

        .add-review-section h2 {
            color: #ffffff;
            font-size: 1.8em;
            margin-bottom: 25px;
            text-align: center;
        }

        .review-form {
            display: flex;
            flex-direction: column;
            gap: 20px;
            max-width: 600px;
            margin: 0 auto;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .form-group label {
            color: #b9bbbe;
            font-weight: 500;
            font-size: 0.95em;
        }

        .form-group input,
        .form-group textarea {
            background: #40444b;
            border: 2px solid #202225;
            color: #ffffff;
            padding: 12px 15px;
            border-radius: 8px;
            font-family: 'Poppins', sans-serif;
            font-size: 1em;
            transition: border-color 0.3s ease;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: #7289da;
        }

        .form-group textarea {
            resize: vertical;
            min-height: 100px;
        }

        .rating-stars {
            display: flex;
            gap: 10px;
            font-size: 2em;
        }

        .rating-stars span {
            cursor: pointer;
            transition: transform 0.2s ease;
            color: #40444b;
        }

        .rating-stars span:hover,
        .rating-stars span.active {
            color: #ffd700;
            transform: scale(1.2);
        }

        .submit-btn {
            background: linear-gradient(135deg, #7289da 0%, #5865f2 100%);
            color: white;
            border: none;
            padding: 15px 40px;
            border-radius: 10px;
            font-size: 1.1em;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(114, 137, 218, 0.4);
        }

        .submit-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(114, 137, 218, 0.6);
        }

        .reviews-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 25px;
            animation: fadeIn 1s ease;
        }

        .review-card {
            background: #2f3136;
            padding: 25px;
            border-radius: 18px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.3);
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            border: 2px solid #40444b;
            position: relative;
        }

        .review-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 3px;
            background: linear-gradient(90deg, #7289da 0%, #5865f2 100%);
            border-radius: 18px 18px 0 0;
        }

        .review-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 35px rgba(0,0,0,0.4);
            border-color: #7289da;
        }

        .review-header {
            display: flex;
            align-items: center;
            margin-bottom: 18px;
        }

        .avatar {
            width: 55px;
            height: 55px;
            border-radius: 50%;
            background: linear-gradient(135deg, #7289da 0%, #5865f2 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: 700;
            font-size: 1.3em;
            margin-right: 15px;
            box-shadow: 0 6px 15px rgba(114, 137, 218, 0.4);
            border: 3px solid #40444b;
            transition: transform 0.3s ease;
        }

        .review-card:hover .avatar {
            transform: scale(1.08);
        }

        .review-info {
            flex: 1;
        }

        .review-author {
            font-weight: 600;
            color: #ffffff;
            font-size: 1.15em;
            margin-bottom: 4px;
        }

        .review-location {
            color: #b9bbbe;
            font-size: 0.85em;
            font-weight: 400;
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .stars {
            color: #ffd700;
            font-size: 1.2em;
            margin-bottom: 12px;
            letter-spacing: 2px;
        }

        .review-text {
            color: #dcddde;
            line-height: 1.6;
            font-size: 0.95em;
            font-weight: 400;
        }

        .verified-badge {
            display: inline-flex;
            align-items: center;
            background: linear-gradient(135deg, #43b581 0%, #3ca374 100%);
            color: white;
            padding: 5px 12px;
            border-radius: 15px;
            font-size: 0.75em;
            font-weight: 600;
            margin-top: 12px;
            box-shadow: 0 3px 10px rgba(67, 181, 129, 0.3);
        }

        .verified-badge::before {
            content: '✓';
            margin-right: 5px;
            font-weight: 700;
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-40px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(40px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @media (max-width: 768px) {
            .header h1 { font-size: 2em; }
            .reviews-grid { grid-template-columns: 1fr; }
            .stat-card { padding: 20px 30px; }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <div class="decorative-icons">
                <div class="dec-icon">⭐</div>
                <div class="dec-icon">💬</div>
                <div class="dec-icon">🎮</div>
                <div class="dec-icon">✨</div>
            </div>
            <div class="discord-icon">💬</div>
            <h1>Discord</h1>
            <div class="subtitle">Minhas Avaliações</div>
            <div class="by-lukazin">BY lukazin referências 🏆</div>
        </div>

        <div class="stats">
            <div class="stat-card">
                <span class="stat-number">23</span>
                <div class="stat-label">Avaliações</div>
            </div>
            <div class="stat-card">
                <span class="stat-number">100%</span>
                <div class="stat-label">Confiável</div>
            </div>
            <div class="stat-card">
                <span class="stat-number">5.0</span>
                <div class="stat-label">Classificação</div>
            </div>
        </div>

        <div class="add-review-section">
            <h2>✍️ Deixe sua Avaliação</h2>
            <form class="review-form" onsubmit="return false;">
                <div class="form-group">
                    <label>Nome de Usuário</label>
                    <input type="text" placeholder="Digite seu nome" required>
                </div>
                <div class="form-group">
                    <label>Avaliação</label>
                    <div class="rating-stars">
                        <span onclick="setRating(1)">⭐</span>
                        <span onclick="setRating(2)">⭐</span>
                        <span onclick="setRating(3)">⭐</span>
                        <span onclick="setRating(4)">⭐</span>
                        <span onclick="setRating(5)">⭐</span>
                    </div>
                </div>
                <div class="form-group">
                    <label>Seu Comentário</label>
                    <textarea placeholder="Conte sua experiência..." required></textarea>
                </div>
                <button type="submit" class="submit-btn" onclick="submitReview()">Enviar Avaliação</button>
            </form>
        </div>

        <div class="reviews-grid">
            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">R</div>
                    <div class="review-info">
                        <div class="review-author">Rafael_mz</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Slk muito confiável 100#</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">G</div>
                    <div class="review-info">
                        <div class="review-author">Gugyh2</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Mn parabéns</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">F</div>
                    <div class="review-info">
                        <div class="review-author">Fufyzin</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Slk kkk<br>Mn slk</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">D</div>
                    <div class="review-info">
                        <div class="review-author">Diego_xr</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">CONFIÁVEL ENTREGOU DIREITINHO</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">V</div>
                    <div class="review-info">
                        <div class="review-author">VUVU</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">passei primeiro o meu tralaledon e mandou pix mn obg tava precisando</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">G</div>
                    <div class="review-info">
                        <div class="review-author">Gutavin</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Slk kkk</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">W</div>
                    <div class="review-info">
                        <div class="review-author">Willian138sj</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Mn kkkkkkk e nós</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">P</div>
                    <div class="review-info">
                        <div class="review-author">Paulo19sj</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Parabéns confiável</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">Q</div>
                    <div class="review-info">
                        <div class="review-author">Que isso</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Mn confiável</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">J</div>
                    <div class="review-info">
                        <div class="review-author">Juliano_jp</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Obrigado mn</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">Z</div>
                    <div class="review-info">
                        <div class="review-author">Zzz</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Fez o pixx</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">M</div>
                    <div class="review-info">
                        <div class="review-author">Matheus_tk</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Nota 100</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">H</div>
                    <div class="review-info">
                        <div class="review-author">Huguzin</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Obggg<br>Slk não compensa<br>Confiável dmssss</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">'-'</div>
                    <div class="review-info">
                        <div class="review-author">'-'</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Confiável acreditem tropa</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">M</div>
                    <div class="review-info">
                        <div class="review-author">Mobilete</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Kk e nós</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">B</div>
                    <div class="review-info">
                        <div class="review-author">Benicio</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">100% Confiável</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">B</div>
                    <div class="review-info">
                        <div class="review-author">Burguesa</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Passei primeiro meu ketchuru e pagou direitinho</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">G</div>
                    <div class="review-info">
                        <div class="review-author">Geladeira 3mil</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Slk boa kkk</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">L</div>
                    <div class="review-info">
                        <div class="review-author">Luis76</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">E nós</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">N</div>
                    <div class="review-info">
                        <div class="review-author">Não chorax</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Finalmente um que não me roubou</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">T</div>
                    <div class="review-info">
                        <div class="review-author">Thiago_99</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Pagou no pxxxx</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">S</div>
                    <div class="review-info">
                        <div class="review-author">Senhor_sigma</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Super confiável</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>

            <div class="review-card">
                <div class="review-header">
                    <div class="avatar">A</div>
                    <div class="review-info">
                        <div class="review-author">Anderson_pr</div>
                        <div class="review-location">📍 Brasil</div>
                    </div>
                </div>
                <div class="stars">⭐⭐⭐⭐⭐</div>
                <div class="review-text">Boa</div>
                <div class="verified-badge">Compra Verificada</div>
            </div>
        </div>
    </div>

    <script>
        let selectedRating = 0;

        function setRating(rating) {
            selectedRating = rating;
            const stars = document.querySelectorAll('.rating-stars span');
            stars.forEach((star, index) => {
                if (index < rating) {
                    star.classList.add('active');
                } else {
                    star.classList.remove('active');
                }
            });
        }

        function submitReview() {
            alert('Função de envio desabilitada nesta demonstração');
        }
    </script>
</body>
</html>

