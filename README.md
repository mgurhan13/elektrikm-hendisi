<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Elektrik Mühendisliği Bilgi Merkezi</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            margin: 0;
            padding: 0;
            color: #333;
            background-color: #f5f5f5;
        }
        
        header {
            background-color: #2c3e50;
            color: white;
            padding: 1rem 0;
            text-align: center;
        }
        
        .container {
            width: 85%;
            margin: auto;
            overflow: hidden;
        }
        
        nav {
            background-color: #34495e;
            color: white;
        }
        
        nav ul {
            padding: 0;
            list-style: none;
            display: flex;
            justify-content: space-around;
        }
        
        nav li {
            padding: 1rem;
        }
        
        nav a {
            color: white;
            text-decoration: none;
        }
        
        .calculator-section {
            background: white;
            padding: 2rem;
            margin: 1rem 0;
            border-radius: 5px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        
        .calculator {
            border: 1px solid #ddd;
            padding: 1rem;
            margin-top: 1rem;
            border-radius: 5px;
        }
        
        input, select, button {
            padding: 0.5rem;
            margin: 0.5rem 0;
            width: 100%;
            box-sizing: border-box;
        }
        
        button {
            background-color: #3498db;
            color: white;
            border: none;
            cursor: pointer;
        }
        
        button:hover {
            background-color: #2980b9;
        }
        
        .result {
            margin-top: 1rem;
            padding: 1rem;
            background-color: #e8f4fc;
            border-radius: 5px;
            display: none;
        }
        
        footer {
            text-align: center;
            padding: 1rem;
            background-color: #2c3e50;
            color: white;
        }
        
        .info-section {
            background: white;
            padding: 2rem;
            margin: 1rem 0;
            border-radius: 5px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <h1>Elektrik Mühendisliği Bilgi ve Hesaplama Merkezi</h1>
            <p>Profesyonel mühendisler ve öğrenciler için kaynaklar</p>
        </div>
    </header>
    
    <nav>
        <div class="container">
            <ul>
                <li><a href="#home">Ana Sayfa</a></li>
                <li><a href="#calculators">Hesaplayıcılar</a></li>
                <li><a href="#resources">Kaynaklar</a></li>
                <li><a href="#about">Hakkımızda</a></li>
                <li><a href="#contact">İletişim</a></li>
            </ul>
        </div>
    </nav>
    
    <div class="container">
        <section id="home" class="info-section">
            <h2>Elektrik Mühendisliğine Hoşgeldiniz</h2>
            <p>Bu platform, elektrik mühendisliği öğrencileri ve profesyonelleri için temel bilgiler, hesaplama araçları ve güncel teknoloji haberleri sunar.</p>
        </section>
        
        <section id="ohm-law" class="calculator-section">
            <h2>Ohm Kanunu Hesaplayıcısı</h2>
            <p>Ohm Kanunu: V = I × R (Gerilim = Akım × Direnç)</p>
            
            <div class="calculator">
                <select id="ohm-calc-type">
                    <option value="voltage">Gerilim (V) Hesapla</option>
                    <option value="current">Akım (I) Hesapla</option>
                    <option value="resistance">Direnç (R) Hesapla</option>
                </select>
                
                <div id="ohm-inputs">
                    <!-- Dinamik olarak inputlar eklenecek -->
                </div>
                
                <button onclick="calculateOhmLaw()">Hesapla</button>
                
                <div id="ohm-result" class="result"></div>
            </div>
        </section>
        
        <section id="power-calc" class="calculator-section">
            <h2>Güç Hesaplayıcısı</h2>
            <p>Elektrik gücü hesaplama: P = V × I (Güç = Gerilim × Akım)</p>
            
            <div class="calculator">
                <label for="voltage">Gerilim (V):</label>
                <input type="number" id="voltage" placeholder="Volt cinsinden girin">
                
                <label for="current">Akım (I):</label>
                <input type="number" id="current" placeholder="Amper cinsinden girin">
                
                <button onclick="calculatePower()">Gücü Hesapla</button>
                
                <div id="power-result" class="result"></div>
            </div>
        </section>
        
        <section id="resistor-color" class="calculator-section">
            <h2>Direnç Renk Kodları Hesaplayıcısı</h2>
            <p>Direnç değerini renk kodlarına göre belirleyin</p>
            
            <div class="calculator">
                <label for="band1">1. Bant:</label>
                <select id="band1">
                    <option value="0">Siyah</option>
                    <option value="1">Kahverengi</option>
                    <option value="2">Kırmızı</option>
                    <option value="3">Turuncu</option>
                    <option value="4">Sarı</option>
                    <option value="5">Yeşil</option>
                    <option value="6">Mavi</option>
                    <option value="7">Mor</option>
                    <option value="8">Gri</option>
                    <option value="9">Beyaz</option>
                </select>
                
                <label for="band2">2. Bant:</label>
                <select id="band2">
                    <option value="0">Siyah</option>
                    <option value="1">Kahverengi</option>
                    <option value="2">Kırmızı</option>
                    <option value="3">Turuncu</option>
                    <option value="4">Sarı</option>
                    <option value="5">Yeşil</option>
                    <option value="6">Mavi</option>
                    <option value="7">Mor</option>
                    <option value="8">Gri</option>
                    <option value="9">Beyaz</option>
                </select>
                
                <label for="multiplier">Çarpan:</label>
                <select id="multiplier">
                    <option value="1">Siyah (x1)</option>
                    <option value="10">Kahverengi (x10)</option>
                    <option value="100">Kırmızı (x100)</option>
                    <option value="1000">Turuncu (x1K)</option>
                    <option value="10000">Sarı (x10K)</option>
                    <option value="100000">Yeşil (x100K)</option>
                    <option value="1000000">Mavi (x1M)</option>
                    <option value="10000000">Mor (x10M)</option>
                    <option value="0.1">Altın (x0.1)</option>
                    <option value="0.01">Gümüş (x0.01)</option>
                </select>
                
                <label for="tolerance">Tolerans:</label>
                <select id="tolerance">
                    <option value="1">Kahverengi (±1%)</option>
                    <option value="2">Kırmızı (±2%)</option>
                    <option value="0.5">Yeşil (±0.5%)</option>
                    <option value="0.25">Mavi (±0.25%)</option>
                    <option value="0.1">Mor (±0.1%)</option>
                    <option value="0.05">Gri (±0.05%)</option>
                    <option value="5">Altın (±5%)</option>
                    <option value="10">Gümüş (±10%)</option>
                </select>
                
                <button onclick="calculateResistor()">Hesapla</button>
                
                <div id="resistor-result" class="result"></div>
            </div>
        </section>
        
        <section id="resources" class="info-section">
            <h2>Elektrik Mühendisliği Kaynakları</h2>
            <h3>Temel Kavramlar</h3>
            <ul>
                <li>Ohm Kanunu ve Uygulamaları</li>
                <li>Kirchhoff Kanunları</li>
                <li>AC/DC Devre Analizi</li>
                <li>Elektromanyetik Teori</li>
                <li>Güç Sistemleri Temelleri</li>
            </ul>
            
            <h3>İleri Konular</h3>
            <ul>
                <li>Sayısal ve Analog Elektronik</li>
                <li>Kontrol Sistemleri</li>
                <li>Enerji Dönüşümü</li>
                <li>Yüksek Gerilim Tekniği</li>
                <li>Akıllı Şebekeler</li>
            </ul>
        </section>
    </div>
    
    <footer>
        <p>&copy; 2023 Elektrik Mühendisliği Bilgi Merkezi | Tüm hakları saklıdır</p>
    </footer>
    
    <script>
        // Ohm Kanunu Hesaplayıcı Dinamik Inputları
        function setupOhmCalculator() {
            const calcType = document.getElementById('ohm-calc-type');
            const inputDiv = document.getElementById('ohm-inputs');
            
            calcType.addEventListener('change', function() {
                let html = '';
                const selectedValue = this.value;
                
                if (selectedValue === 'voltage') {
                    html = `
                        <label for="current">Akım (I) (Amper):</label>
                        <input type="number" id="current-ohm" placeholder="Akım değerini girin">
                        
                        <label for="resistance">Direnç (R) (Ohm):</label>
                        <input type="number" id="resistance-ohm" placeholder="Direnç değerini girin">
                    `;
                } else if (selectedValue === 'current') {
                    html = `
                        <label for="voltage">Gerilim (V) (Volt):</label>
                        <input type="number" id="voltage-ohm" placeholder="Gerilim değerini girin">
                        
                        <label for="resistance">Direnç (R) (Ohm):</label>
                        <input type="number" id="resistance-ohm" placeholder="Direnç değerini girin">
                    `;
                } else if (selectedValue === 'resistance') {
                    html = `
                        <label for="voltage">Gerilim (V) (Volt):</label>
                        <input type="number" id="voltage-ohm" placeholder="Gerilim değerini girin">
                        
                        <label for="current">Akım (I) (Amper):</label>
                        <input type="number" id="current-ohm" placeholder="Akım değerini girin">
                    `;
                }
                
                inputDiv.innerHTML = html;
            });
            
            // İlk yükleme için tetikle
            calcType.dispatchEvent(new Event('change'));
        }
        
        // Ohm Kanunu Hesaplama Fonksiyonu
        function calculateOhmLaw() {
            const calcType = document.getElementById('ohm-calc-type').value;
            const resultDiv = document.getElementById('ohm-result');
            let result = 0;
            let formula = '';
            
            try {
                if (calcType === 'voltage') {
                    const I = parseFloat(document.getElementById('current-ohm').value);
                    const R = parseFloat(document.getElementById('resistance-ohm').value);
                    result = I * R;
                    formula = `V = I × R = ${I} × ${R} = ${result.toFixed(2)} V`;
                } else if (calcType === 'current') {
                    const V = parseFloat(document.getElementById('voltage-ohm').value);
                    const R = parseFloat(document.getElementById('resistance-ohm').value);
                    result = V / R;
                    formula = `I = V / R = ${V} / ${R} = ${result.toFixed(2)} A`;
                } else if (calcType === 'resistance') {
                    const V = parseFloat(document.getElementById('voltage-ohm').value);
                    const I = parseFloat(document.getElementById('current-ohm').value);
                    result = V / I;
                    formula = `R = V / I = ${V} / ${I} = ${result.toFixed(2)} Ω`;
                }
                
                resultDiv.innerHTML = `<strong>Sonuç:</strong> ${formula}`;
                resultDiv.style.display = 'block';
            } catch (e) {
                resultDiv.innerHTML = '<strong>Hata:</strong> Lütfen geçerli değerler girin';
                resultDiv.style.display = 'block';
            }
        }
        
        // Güç Hesaplama Fonksiyonu
        function calculatePower() {
            const V = parseFloat(document.getElementById('voltage').value);
            const I = parseFloat(document.getElementById('current').value);
            const resultDiv = document.getElementById('power-result');
            
            if (isNaN(V) || isNaN(I)) {
                resultDiv.innerHTML = '<strong>Hata:</strong> Lütfen geçerli değerler girin';
                resultDiv.style.display = 'block';
                return;
            }
            
            const P = V * I;
            const formula = `P = V × I = ${V} × ${I} = ${P.toFixed(2)} W`;
            
            resultDiv.innerHTML = `<strong>Sonuç:</strong> ${formula}`;
            resultDiv.style.display = 'block';
        }
        
        // Direnç Renk Kodu Hesaplama Fonksiyonu
        function calculateResistor() {
            const band1 = parseInt(document.getElementById('band1').value);
            const band2 = parseInt(document.getElementById('band2').value);
            const multiplier = parseFloat(document.getElementById('multiplier').value);
            const tolerance = parseFloat(document.getElementById('tolerance').value);
            
            const value = (band1 * 10 + band2) * multiplier;
            let displayValue = '';
            
            if (value >= 1000000) {
                displayValue = (value / 1000000) + ' MΩ';
            } else if (value >= 1000) {
                displayValue = (value / 1000) + ' kΩ';
            } else {
                displayValue = value + ' Ω';
            }
            
            const resultDiv = document.getElementById('resistor-result');
            resultDiv.innerHTML = `
                <strong>Direnç Değeri:</strong> ${displayValue}<br>
                <strong>Tolerans:</strong> ±${tolerance}%
            `;
            resultDiv.style.display = 'block';
        }
        
        // Sayfa yüklendiğinde çalışacak fonksiyonlar
        window.onload = function() {
            setupOhmCalculator();
        };
    </script>
</body>
</html>
