<!DOCTYPE html>
<html lang="pt-br">
<head>
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-0XD40MYM66"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-0XD40MYM66');
</script>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
  /* --- CONFIGURAÇÕES GERAIS --- */
  * { box-sizing: border-box; }
  body, html { 
    margin: 0; padding-top: 0px; width: 100%; overflow-x: hidden;
    font-family: 'Impact', Arial, sans-serif; 
  }

   /* --- 1. SEÇÃO DA CAPA --- */
  .capa {
    position: relative;
    width: 100%;
    height: 80%;
    background: #ffa51eff;
    display: flex;
    align-items: center; 
    justify-content: center; /* Centraliza o bloco de conteúdo na tela */
    overflow: hidden;
  }

  /* Container para alinhar as duas colunas em paralelo */
  .capa-container {
    display: flex;
    flex-direction: row-reverse; /* Texto na direita, objetos na esquerda */
    width: 100%;
    max-width: 1200px; /* Define o espaço máximo onde tudo acontece */
    align-items: center;
    justify-content: space-between;
    padding: 0 20px;
    z-index: 5;
  }

  /* COLUNA DO TEXTO (DIREITA) */
  .coluna-texto {
    flex: 1;
    max-width: 500px;
    padding: 20px;
    text-align: left;
    z-index: 10;
  }

  .coluna-texto h1 {
    font-size: 60px;
    color: white;
    line-height: 1.1;
    margin-bottom: 20px;
  }

  /* COLUNA DOS OBJETOS (ESQUERDA) */
  .coluna-objetos {
    flex: 1;
    height: 500px; /* Espaço vertical controlado */
    max-width: 600px;
    position: relative; 
    display: flex;
    justify-content: center;
    align-items: center;
  }

  /* ELEMENTOS FLUTUANTES */
  .objeto-flutuante {
    position: absolute;
    width: 200px; /* Tamanho levemente menor para caber melhor */
    height: 200px;
    pointer-events: none;
    object-fit: contain;
    filter: drop-shadow(0 15px 30px rgba(0,0,0,0.2));
  }

  /* Posicionamento restrito ao container da esquerda */
  .obj1 { top: 0%; left: 0%; animation: flutuar 6s ease-in-out infinite; }
  .obj2 { width: 370px; height: 370px; top: 10%; right: 10%; animation: flutuar 8s ease-in-out infinite reverse; }
  .obj3 { bottom: 5%; left: 20%; animation: flutuar 7s ease-in-out infinite 1s; }
  .obj4 { bottom: 20%; left: -5%; animation: flutuar 9s ease-in-out infinite 0.5s; }

  @keyframes flutuar {
    0%, 100% { transform: translateY(0px) rotate(0deg); }
    50% { transform: translateY(-25px) rotate(8deg); }
  }

  .btn-wa {
  text-decoration: none; 
  background-color: #6007c8ff; 
  color: white;
  padding: 20px 40px; 
  border-radius: 35px; 
  font-size: 20px;
  display: inline-block; 
  transition: 0.3s;
  box-shadow: 0 10px 20px rgba(0,0,0,0.2);
  font-family: Arial, sans-serif;
  
  /* --- SOLUÇÃO PARA NÃO QUEBRAR LINHA --- */
  white-space: nowrap; /* Impede que o texto pule para a linha de baixo */
  display: inline-flex; /* Melhor para alinhar texto e ícones internamente */
  align-items: center;
  justify-content: center;
}
/* --- AJUSTE NO RODAPÉ --- */
  .rodape {
    width: 100%; 
    height: 100vh;
    display: flex;
  flex-direction: column;
  align-items: felx-end; /* Alinha o container no fundo da imagem */
  justify-content: center;
  text-align: center;  
    background-image: url('https://lh3.googleusercontent.com/u/0/d/1d5pZwxfo9vkLnPVZJ66Njfra3NAdrWq1'); 
    background-size: cover; 
    background-position: center; 
    padding-bottom: 50px;
  }

  /* Novo container para garantir o empilhamento vertical */
  .rodape-container {
    display: flex;
    flex-direction: column; /* Força o botão de rede social a ficar abaixo */
    align-items: center;    /* Centraliza os botões horizontalmente */
    gap: 20px;              /* Espaço entre o botão de orçamento e o de rede social */
    width: 100%;
  }

  /* Resetando margem do botão de rede social para não sobrar espaço */
  .redes-sociais {
    margin-top: 0; 
    display: flex;
    justify-content: center;
  }
/* Ajuste para que o botão de rede social não seja maior que o de orçamento no Mobile */
  @media (max-width: 992px) {
    .btn-social {
      width: 80%;           /* Mesma largura do btn-wa que definimos antes */
      max-width: 320px;
    }
  }

  @media (max-width: 992px) {
    .capa {
      height: 80%; /* Garante que a seção tenha o tamanho da tela */
padding: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden; /* Corta qualquer coisa que tente criar scroll para baixo */
    }

    .capa-container {
      flex-direction: column;
      width: 100%;
      height: 100%;
      justify-content: center;
      position: relative; /* Referência para os objetos */
    }

    .coluna-texto {      
z-index: 10; /* Fica acima de tudo */
      position: relative;
      text-align: center;
      width: 100%;
    }
.coluna-texto h1{
font-size: 35px;
    color: white;
    line-height: 1.1;
    margin-bottom: 20px;
}
coluna-texto h2{
font-size: 12px;
    color: white;
    line-height: 1.1;
    margin-bottom: 20px;
}

    /* --- AJUSTE DOS OBJETOS PARA NÃO CRIAR ESPAÇO --- */
    .coluna-objetos {
      position: absolute; /* Tira a div do fluxo (ela não empurra nada para baixo) */
      top: 0;
      left: 0;
      width: 100%;
      height: 60vh; /* Ocupa apenas o tamanho da capa */
      z-index: 1;    /* Fica atrás do texto */
      margin: 0;
      padding: 0;
      pointer-events: none; /* Deixa clicar no botão através dela */
    }

    .objeto-flutuante {
      width: 70px; 
      height: 70px;
    }

    /* Posições fixas em relação à tela do celular, sem esticar a página */
    .obj1 { top: 10%; left: 5%; bottom: auto; }
    .obj2 { width: 140px; height: 140px; top: 20%; right: 2%; bottom: auto; }
    .obj3 { bottom: 1%; left: 83%; top: auto; }
    .obj4 { bottom: 10%; right: 8%; top: auto; }
  

/* --- ALTERAÇÃO DO BOTÃO NO MOBILE --- */
    .btn-wa {
      width: 80%;           /* Faz o botão ocupar a largura disponível */
      max-width: 320px;      /* Mas não deixa ele ficar gigante em tablets */
      padding: 18px 20px;    /* Ajusta o respiro interno */
      font-size: 17px;       /* Fonte levemente menor para caber em uma linha */
      border-radius: 30px;   /* Cantos um pouco menos arredondados (opcional, estilo moderno) */
      text-transform: uppercase;
      font-weight: bold;
      letter-spacing: 1px;
    }
}

  /* --- 2. SEÇÃO DE CARDS --- */
  .secao-cards { 
    padding: 60px 10px; background: #f9f9f9; 
    display: flex; flex-direction: column; align-items: center; 
  }

  /* --- 3. SEÇÃO TRANSFORMAÇÃO --- */
  .secao-transformacao {
    display: flex; align-items: center; justify-content: center;
    padding: 80px 5%; background-color: #ffffff; gap: 40px;
    width: 100%; margin: 0 auto;
  }

  .texto-transformacao { flex: 1; }
  .texto-transformacao h2 { color: #f97e14ff; font-size: 45px; line-height: 1.1; margin: 0; }
  .texto-transformacao span { color: #6007c8ff; display: block; }

  .container-midia {
    flex: 1.5;
    width: 100%;
    display: flex;
    justify-content: center;
  }

  /* TÉCNICA 16:9 RESPONSIVA FIXA */
  .midia-box {
    position: relative;
    width: 100%;
    padding-bottom: 56.25%; /* Proporção 16:9 */
    height: 0;
    border-radius: 30px;
    overflow: hidden;
    box-shadow: 0 10px 30px rgba(0,0,0,0.15);
  }

  .midia-box iframe {
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100%;
    border: none;
  }

  /* --- 4. RODAPÉ --- */
  .rodape {
    width: 100%;
    display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
    background-image: url('https://lh3.googleusercontent.com/u/0/d/1d5pZwxfo9vkLnPVZJ66Njfra3NAdrWq1'); 
    background-size: cover; background-position: center; padding-bottom: 50px;

  }

  /* TYPEWRITER & CARDS */
  .typing-wrapper { color: #f97e14ff; text-align: center; margin-bottom: 40px; width: 100%; line-height: 1.2; }
  .dynamic-text { color: #6007c8ff; }
  .cursor { display: inline-block; width: 3px; background-color: #6007c8ff; animation: blink 0.8s infinite; }
  @keyframes blink { 0%, 100% { opacity: 1; } 50% { opacity: 0; } }

  .img-box { width: 100%; overflow: hidden; box-shadow: 0 4px 10px rgba(0,0,0,0.1); transition: all 0.6s; }
  .img-box img { width: 100%; height: 100%; object-fit: cover; display: block; transition: 0.6s; }
  .titulo-card { color: #6007c8ff; text-align: center; margin-top: 12px; white-space: nowrap; }

  .desktop-grid { display: flex; justify-content: center; gap: 20px; width: 100%; max-width: 1200px; }
  .desktop-grid .item { flex: 1; max-width: 320px; }
  .desktop-grid .img-box { height: 350px; border-radius: 30px; }
  .desktop-grid .titulo-card { font-size: 35px; }

  .mobile-carrossel { display: none; flex-direction: row; overflow-x: auto; gap: 15px; padding: 10px; width: 100%; }
  .mobile-carrossel .item { flex: 0 0 85px; }
  .mobile-carrossel .img-box { height: 100px; border-radius: 15px; }
  .mobile-carrossel .titulo-card { font-size: 15px; }

  .btn-wa {
    text-decoration: none; background-color: #6007c8ff; color: white; border-radius: 50px;
    display: inline-flex; align-items: center; justify-content: center; transition: 0.3s;
  }

  /* --- RESPONSIVIDADE CORRIGIDA (VÍDEO + CARDS) --- */
  @media (max-width: 768px) {
    /* Vídeo Mobile */
    .secao-transformacao { flex-direction: column; text-align: center; padding: 40px 15px; }
    .container-midia { width: 100%; }
    .midia-box { border-radius: 15px; } /* Ajuste de borda no mobile */
    .texto-transformacao h2 { font-size: 32px; margin-bottom: 20px; }

    /* Mantendo seus Cards Mobile */
    .typing-wrapper { font-size: 25px; }
    .desktop-grid { display: none !important; }
    .mobile-carrossel { display: flex !important; }
    .btn-wa { font-size: 15px; padding: 15px 30px; }
    .secao-cards { padding: 30px 5px; }
  }

  @media (min-width: 769px) {
    .item:hover .img-box img { transform: scale(1.1); }
    .btn-wa { font-size: 35px; padding: 25px 60px; }
    .typing-wrapper { font-size: 35px; }
  }
/* Container para alinhar os botões lado a lado no PC e empilhados no Mobile */
.redes-sociais {
  display: flex;
  gap: 15px;
  justify-content: center;
  flex-wrap: wrap; /* Permite quebrar linha se não couber */
  margin-top: 20px;
}

.btn-social {
  text-decoration: none;
  color: white;
  padding: 12px 25px;
  border-radius: 35px;
  font-family: Arial, sans-serif;
  font-weight: bold;
  font-size: 14px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px; /* Espaço entre ícone e texto */
  transition: transform 0.3s, box-shadow 0.3s;
  white-space: nowrap;
  box-shadow: 0 4px 15px rgba(0,0,0,0.2);
}

.btn-social img {
  width: 20px; /* Tamanho do ícone */
  height: 20px;
  filter: brightness(0) invert(1); /* Deixa o ícone branco */
}

/* Cores das Redes */
.instagram { background: linear-gradient(45deg, #f09433, #e6683c, #dc2743, #cc2366, #bc1888); }

/* Efeito de Hover (Passar o mouse) */
.btn-social:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(0,0,0,0.3);
}

/* Ajuste Mobile */
@media (max-width: 800px) {
  .redes-sociais {
    flex-direction: column; /* Empilha botões no celular */
    align-items: center;
  }
  
  .btn-social {
    width: 100%;
    max-width: 300px; /* Alinha com o tamanho do seu botão de orçamento */
  }
}

}
</style>
</head>
<body>

    <section class="capa">
    <div class="capa-container">
      


      <div class="coluna-objetos">
        <img src="https://lh3.googleusercontent.com/u/0/d/1QlOO-R-GZ5A9P9SHVQUx_xASvVbSO0qB" class="objeto-flutuante obj1" alt="peça 3d">
        <img src="https://lh3.googleusercontent.com/u/0/d/18MNnEdztxVMDaYEJFIRN-i9GZp0G0Ntw" class="objeto-flutuante obj2" alt="engrenagem">
        <img src="https://lh3.googleusercontent.com/u/0/d/1k_LD5u2yaiYU5cGu67tGQSKD9lLcsReY" class="objeto-flutuante obj3" alt="filamento">
        <img src="https://lh3.googleusercontent.com/u/0/d/1RH9H5co2as1-TEQ5qOKvnYScH95IO4go" class="objeto-flutuante obj4" alt="logo">
      </div>
<div class="coluna-texto">
        <h1>Personalize <br><span style="color: #6007c8ff;">suas Ideias</span></h1>
        <h2 style="color: white; font-family: sans-serif; margin-bottom: 30px;">
          Como você já imaginou em 3D!
        </h2>
        <a href="https://wa.me/5582982345850" target="_blank" class="btn-wa">SOLICITAR ORÇAMENTO</a>
      </div>
    </div>

  </section>

  <section class="secao-cards">
    <div class="typing-wrapper">
      Imprima sua ideia <span class="dynamic-text" id="typewriter"></span><span class="cursor"> </span>
    </div>

    <div class="desktop-grid">
      <div class="item"><div class="img-box"><img src="https://lh3.googleusercontent.com/u/0/d/1nK6Xced-gQ4nMWNvKVPRxT3Su562XWz5"></div><div class="titulo-card">Ferramentas</div></div>
      <div class="item"><div class="img-box"><img src="https://lh3.googleusercontent.com/u/0/d/1Cwk9aq9HQaHii07xyvN5sKI3EI494_ou"></div><div class="titulo-card">Press-Kit</div></div>
      <div class="item"><div class="img-box"><img src="https://lh3.googleusercontent.com/u/0/d/1dIAwZ2JRizZYYd5KZPg5aSAIskG5MmBN"></div><div class="titulo-card">Logo temáticas</div></div>
    </div>

    <div class="mobile-carrossel">
      <div class="item"><div class="img-box"><img src="https://lh3.googleusercontent.com/u/0/d/1nK6Xced-gQ4nMWNvKVPRxT3Su562XWz5"></div><div class="titulo-card">Ferramentas</div></div>
      <div class="item"><div class="img-box"><img src="https://lh3.googleusercontent.com/u/0/d/1Cwk9aq9HQaHii07xyvN5sKI3EI494_ou"></div><div class="titulo-card">Press-Kit</div></div>
      <div class="item"><div class="img-box"><img src="https://lh3.googleusercontent.com/u/0/d/1dIAwZ2JRizZYYd5KZPg5aSAIskG5MmBN"></div><div class="titulo-card">Logo temáticas</div></div>
    </div>
  </section>

  <section class="secao-transformacao">
    <div class="texto-transformacao">
      <h2>Transformando Ideia <span>em Matéria</span></h2>
      <p style="font-family: sans-serif; color: #555; margin-top: 15px; font-size: 18px;">
        Da modelagem digital ao ultimo cabamento, cuidado de cada detalhe para dar vida aos seus projetos mais criativos.
      </p>
    </div>

    <div class="container-midia">
      <div class="midia-box">
        <iframe src="https://www.youtube.com/embed/N_dEykrkZxA" title="Transformando Ideia em Matéria" allowfullscreen></iframe>
      </div>
    </div>
  </section>

  <section class="rodape">
    <a href="https://wa.me/5582982345850" target="_blank" class="btn-wa">SOLICITAR ORÇAMENTO</a>

<div class="redes-sociais">
  <a href="https://www.instagram.com/impressao_encantada/" class="btn-social instagram">
    <img src="https://cdn-icons-png.flaticon.com/512/2111/2111463.png" alt="Instagram">
    INSTAGRAM
  </a>
  </section>

  <script>
    const textElement = document.getElementById("typewriter");
    const phrases = ["Cosplay", "de Ferramentas", "de Presentear", "Única"];
    let phraseIndex = 0, charIndex = 0, isDeleting = false;

    function typeAction() {
      const currentPhrase = phrases[phraseIndex];
      textElement.textContent = isDeleting ? currentPhrase.substring(0, charIndex - 1) : currentPhrase.substring(0, charIndex + 1);
      charIndex = isDeleting ? charIndex - 1 : charIndex + 1;
      let typeSpeed = isDeleting ? 80 : 150;

      if (!isDeleting && charIndex === currentPhrase.length) { isDeleting = true; typeSpeed = 2000; }
      else if (isDeleting && charIndex === 0) { isDeleting = false; phraseIndex = (phraseIndex + 1) % phrases.length; typeSpeed = 500; }
      setTimeout(typeAction, typeSpeed);
    }
    document.addEventListener("DOMContentLoaded", () => setTimeout(typeAction, 500));
  </script>
<script>
  function navegar(alvo, url) {
    // Fecha o menu mobile primeiro
    document.getElementById('check').checked = false;
    
    // Comando para mudar a página inteira (sai do iframe)
    window.open(url, '_top');
  }

  // Mantém a funcionalidade de fechar o menu ao clicar em links internos (#)
  document.querySelectorAll('.nav-links a').forEach(link => {
    link.addEventListener('click', () => {
      document.getElementById('check').checked = false;
    });
  });
</script>
</body>
</html>
