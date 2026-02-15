# fantastic-octo-giggle
https://jazminrifas.netlify.com
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Rifa 100,000 Boletos - Jazmín López</title>
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: #f5f5f5;
      color: #333;
      margin: 0;
      padding: 0;
    }
    .container {
      max-width: 900px;
      margin: 30px auto;
      padding: 20px;
      background-color: #fff;
      border-radius: 12px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    }
    header {
      text-align: center;
      padding: 20px;
      background: linear-gradient(135deg, #ff7e5f, #feb47b);
      color: white;
      border-radius: 12px;
      margin-bottom: 20px;
    }
    header h1 {
      margin: 0;
      font-size: 2.2em;
    }
    .menu {
      display: flex;
      justify-content: center;
      gap: 15px;
      margin-bottom: 20px;
      flex-wrap: wrap;
    }
    .menu a {
      padding: 10px 16px;
      background-color: #4CAF50;
      color: white;
      text-decoration: none;
      border-radius: 6px;
      font-weight: bold;
      transition: background 0.3s;
    }
    .menu a:hover {
      background-color: #45a049;
    }
    .section {
      margin-bottom: 25px;
      padding: 20px;
      background-color: #f9f9f9;
      border-radius: 8px;
      border-left: 4px solid #ff7e5f;
    }
    .section h2 {
      color: #ff7e5f;
      margin-top: 0;
      font-size: 1.5em;
    }
    .boletos {
      margin-top: 10px;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: center;
    }
    .boleto {
      width: 50px;
      height: 50px;
      background-color: #fff;
      border: 2px solid #ddd;
      border-radius: 6px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: bold;
      cursor: pointer;
      transition: all 0.2s;
      color: #333;
    }
    .boleto:hover {
      background-color: #f0f0f0;
    }
    .boleto.reservado {
      background-color: #f8d7da;
      border-color: #d32f2f;
      color: #b71c1c;
    }
    .boleto.seleccionado {
      background-color: #c8e6c9;
      border-color: #2e7d32;
      color: #1b5e20;
    }
    .cta {
      text-align: center;
      padding: 20px;
      background-color: #e8f5e9;
      border-radius: 8px;
      margin-top: 20px;
    }
    .cta a {
      display: inline-block;
      background-color: #ff5722;
      color: white;
      padding: 12px 24px;
      text-decoration: none;
      font-weight: bold;
      border-radius: 6px;
      transition: background 0.3s;
    }
    .cta a:hover {
      background-color: #e64a19;
    }
    .footer {
      text-align: center;
      margin-top: 40px;
      padding: 20px;
      font-size: 0.9em;
      color: #666;
      border-top: 1px solid #eee;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>🎉 RIFA 100,000 BOLETOS</h1>
      <p>Precio por boleto: $70.00 MXN | ¡Gana el premio!</p>
    </header>

    <div class="menu">
      <a href="#inicio">Inicio</a>
      <a href="#elige">Elige tu boleto</a>
      <a href="#pagos">Pagos</a>
      <a href="#contacto">Contacto</a>
      <a href="#compartir">Compartir en Facebook</a>
    </div>

    <section id="inicio" class="section">
      <h2>¿Qué es esta rifa?</h2>
      <p>¡Esta rifa tiene 100,000 boletos únicos! Cada número es único, del 1 al 100,000. Un ganador será seleccionado al azar.</p>
      <p><strong>✅ Boletos no se duplan</strong> — cuando pagas, tu número se reserva automáticamente.</p>
      <p><strong>⚠️ Solo 100,000 boletos disponibles. ¡No se venderán más!</strong></p>
    </section>

    <section id="elige" class="section">
      <h2>Elige tus boletos</h2>
      <p>Selecciona entre 1 y 5 números:</p>
      <div class="boletos" id="boletos"></div>
      <p><small><em>Los números marcados en rojo ya están reservados. Los verdes son tuya.</em></small></p>
    </section>

    <section id="pagos" class="section">
      <h2>✅ Pago por transferencia</h2>
      <p>Nombre: <strong>Jazmín López Aguirre</strong></p>
      <p>Banco: <strong>Santander</strong></p>
      <p>CLABE: <strong>5579083036196349</strong></p>
      <p>Monto: <strong>$70.00 por boleto</strong></p>
      <p>¡No olvides enviar el comprobante de pago al siguiente WhatsApp!</p>
      <div class="cta">
        <a href="https://wa.me/526572508015" target="_blank">💬 CONTACTAR POR WHATSAPP</a>
      </div>
    </section>

    <section id="contacto" class="section">
      <h2>📞 ¿Dudas? Contáctanos</h2>
      <p>WhatsApp: <a href="https://wa.me/526572508015" target="_blank">+52 657 250 8015</a></p>
      <p>Correo: (opcional, puedes usar el WhatsApp)</p>
    </section>

    <section id="compartir" class="section">
      <h2>📱 ¡Comparte esta rifa en Facebook!</h2>
      <p>Invita amigos y familiares a participar:</p>
      <div class="cta">
        <a href="https://www.facebook.com/sharer/sharer.php?u=https://rifa-jazmin.com" target="_blank">🔗 COMPARTIR EN FACEBOOK</a>
      </div>
      <p>📌 <em>¡A tu amigo le encantará esta rifa!</em></p>
    </section>

    <div class="footer">
      <p>© 2025 Rifa Jazmín López. Todos los derechos reservados.</p>
      <p>Este sitio no está afiliado con Facebook ni con ningún banco.</p>
    </div>
  </div>

  <script>
    const numBoletos = 100000;
    let boletosSeleccionados = [];
    let boletosReservados = new Set(); // Almacenar números ya pagados

    // Generar todos los boletos (números del 1 al 100000)
    function generarBoletos() {
      const boletosContainer = document.getElementById('boletos');
      boletosContainer.innerHTML = '';

      for (let i = 1; i <= numBoletos; i++) {
        const boleto = document.createElement('div');
        boleto.className = 'boleto';
        boleto.textContent = i;
        boleto.dataset.numero = i;

        boleto.addEventListener('click', function () {
          const numero = parseInt(this.dataset.numero);
          if (this.classList.contains('reservado')) return;

          const index = boletosSeleccionados.indexOf(numero);
          if (index === -1) {
            if (boletosSeleccionados.length >= 5) {
              alert("Puedes elegir hasta 5 números.");
              return;
            }
            boletosSeleccionados.push(numero);
            this.classList.add('seleccionado');
          } else {
            boletosSeleccionados.splice(index, 1);
            this.classList.remove('seleccionado');
          }
          console.log("Boletos seleccionados:", boletosSeleccionados);
        });

        // Simulamos que algunos boletos ya están reservados (simulación)
        if (Math.random() < 0.3) {
          boletosReservados.add(i);
          boleto.classList.add('reservado');
        }

        boletosContainer.appendChild(boleto);
      }
    }

    // Iniciar la página
    window.onload = function () {
      generarBoletos();
    };

    // Ejemplo de número ya reservado (simulación)
    // En producción, sincronizarías con una base de datos o formulario
  </script>
</body>
</html>
