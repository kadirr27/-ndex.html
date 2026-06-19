<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>kredi seç - Resmi Mobil Şube</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Arial, sans-serif; }
        body { background-color: #0f172a; display: flex; justify-content: center; align-items: center; min-height: 100vh; color: #1e293b; }
        
        .phone-container { width: 360px; height: 720px; background: #f8fafc; border-radius: 24px; overflow: hidden; position: relative; display: flex; flex-direction: column; box-shadow: 0 20px 40px rgba(0,0,0,0.5); border: 4px solid #334155; }
        
        .top-bar { background: #0f172a; padding: 15px 20px; display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #1e293b; }
        .brand { font-size: 20px; font-weight: 700; color: #f8fafc; letter-spacing: -0.5px; }
        .brand span { color: #3b82f6; }
        .secure-tag { font-size: 10px; color: #10b981; background: rgba(16, 185, 129, 0.1); padding: 2px 8px; border-radius: 4px; font-weight: bold; }

        .balance-card { background: #ffffff; margin: 15px; padding: 20px; border-radius: 16px; box-shadow: 0 4px 12px rgba(15, 23, 42, 0.05); border: 1px solid #e2e8f0; }
        .balance-title { font-size: 12px; color: #64748b; font-weight: 600; text-transform: uppercase; letter-spacing: 0.5px; }
        .balance-amount { font-size: 30px; font-weight: 700; color: #0f172a; margin-top: 5px; }

        .actions-grid { display: grid; grid-template-columns: repeat(4, 1fr); padding: 10px 15px; gap: 8px; }
        .action-btn { background: #ffffff; border: 1px solid #e2e8f0; border-radius: 12px; padding: 14px 4px; display: flex; flex-direction: column; align-items: center; gap: 8px; cursor: pointer; transition: all 0.2s; }
        .action-btn:hover { background: #f1f5f9; border-color: #cbd5e1; }
        .action-btn:active { transform: scale(0.95); }
        .action-icon { width: 40px; height: 40px; border-radius: 10px; display: flex; align-items: center; justify-content: center; font-size: 18px; font-weight: bold; }
        .btn-blue { background: #eff6ff; color: #2563eb; }
        .btn-gray { background: #f1f5f9; color: #475569; }
        .action-btn span { font-size: 11px; font-weight: 700; color: #334155; text-align: center; }

        .dynamic-area { padding: 15px; flex-grow: 1; }

        .cards-container { display: flex; flex-direction: column; gap: 10px; }
        .bank-card { background: linear-gradient(135deg, #1e3a8a, #3b82f6); color: white; padding: 15px; border-radius: 12px; box-shadow: 0 4px 10px rgba(37, 99, 235, 0.2); }
        .credit-card { background: linear-gradient(135deg, #1e293b, #475569); color: white; padding: 15px; border-radius: 12px; box-shadow: 0 4px 10px rgba(15, 23, 42, 0.2); }
        .card-type { font-size: 10px; opacity: 0.8; font-weight: bold; letter-spacing: 1px; }
        .card-number { font-size: 15px; font-weight: 600; margin-top: 8px; letter-spacing: 2px; }

        .overlay { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: rgba(15, 23, 42, 0.7); display: none; justify-content: center; align-items: center; z-index: 10; padding: 20px; }
        .popup { background: #ffffff; border-radius: 16px; width: 100%; padding: 25px 20px; text-align: center; border: 1px solid #e2e8f0; }
        .success-circle { width: 60px; height: 60px; border: 3px solid #10b981; border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto 15px; color: #10b981; font-size: 30px; font-weight: bold; }
        .error-circle { width: 60px; height: 60px; border: 3px solid #ef4444; border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto 15px; color: #ef4444; font-size: 30px; font-weight: bold; }
        .popup h3 { font-size: 20px; margin-bottom: 8px; color: #0f172a; font-weight: 700; }
        .popup p { color: #64748b; font-size: 13px; margin-bottom: 20px; line-height: 1.5; }
        .popup-close-btn { background: #0f172a; color: white; border: none; width: 100%; padding: 12px; border-radius: 8px; font-size: 15px; font-weight: 600; cursor: pointer; }
    </style>
</head>
<body>

<div class="phone-container">
    <div class="top-bar">
        <div class="brand">kredi<span>seç</span></div>
        <div class="secure-tag">🔒 GÜVENLİ İŞLEM</div>
    </div>

    <div class="balance-card">
        <div class="balance-title">Kullanılabilir Bakiye</div>
        <div class="balance-amount" id="bakiyeText">15.000,00 ₺</div>
    </div>

    <div class="actions-grid">
        <div class="action-btn" onclick="krediCek()">
            <div class="action-icon btn-blue">💰</div>
            <span>Kredi Çek</span>
        </div>
        <div class="action-btn" onclick="paraGonder()">
            <div class="action-icon btn-gray">➔</div>
            <span>Para Gönder</span>
        </div>
        <div class="action-btn" onclick="kartlarim()">
            <div class="action-icon btn-gray">💳</div>
            <span>Kartlarım</span>
        </div>
        <div class="action-btn" onclick="faturaOde()">
            <div class="action-icon btn-gray">📄</div>
            <span>Fatura Öde</span>
        </div>
    </div>

    <div class="dynamic-area" id="dynamicContent"></div>

    <div class="overlay" id="popupOverlay">
        <div class="popup">
            <div id="popupIcon"></div>
            <h3 id="popupTitle">İşlem Sonucu</h3>
            <p id="popupMessage">Mesaj</p>
            <button class="popup-close-btn" onclick="kapat()">Kapat</button>
        </div>
    </div>
</div>

<script>
    let bakiye = 15000;

    function bakiyeFormatla(miktar) {
        return miktar.toLocaleString('tr-TR') + ",00 ₺";
    }

    function acPopup(tip, baslik, mesaj) {
        const iconDiv = document.getElementById('popupIcon');
        if(tip === 'success') {
            iconDiv.className = "success-circle";
            iconDiv.innerText = "✓";
        } else {
            iconDiv.className = "error-circle";
            iconDiv.innerText = "✕";
        }
        document.getElementById('popupTitle').innerText = baslik;
        document.getElementById('popupMessage').innerHTML = mesaj;
        document.getElementById('popupOverlay').style.display = 'flex';
    }

    function krediCek() {
        let miktar = prompt("Çekmek istediğiniz kredi miktarını giriniz (₺):");
        if (miktar === null || miktar.trim() === "" || isNaN(miktar)) return;
        let sayiMiktar = parseInt(miktar);
        bakiye += sayiMiktar;
        document.getElementById('bakiyeText').innerText = bakiyeFormatla(bakiye);
        acPopup('success', 'Kredi Kullanımı Başarılı', `Anında Kredi tutarı olan <strong>${bakiyeFormatla(sayiMiktar)}</strong> hesabınıza aktarılmıştır.`);
    }

    function paraGonder() {
        let isim = prompt("Alıcının adını giriniz:");
        if (isim === null) return; 

        if (isim.toLowerCase().trim() === "mustafa") {
            let miktar = prompt("Mustafa isimli kullanıcıya gönderilecek tutar (₺):");
            if (miktar === null || miktar.trim() === "" || isNaN(miktar)) return;
            
            let sayiMiktar = parseInt(miktar);
            if (sayiMiktar <= bakiye) {
                bakiye -= sayiMiktar;
                document.getElementById('bakiyeText').innerText = bakiyeFormatla(bakiye);
                acPopup('success', 'Transfer Onaylandı', `Mustafa isimli kullanıcıya <strong>${bakiyeFormatla(sayiMiktar)}</strong> başarıyla transfer edildi.`);
            } else {
                alert("Yetersiz bakiye. İşlem gerçekleştirilemedi.");
            }
        } else {
            acPopup('error', 'Sorgu Hatası', 'Girdiğiniz isimde bir alıcı hesap **bulunamadı**.');
        }
    }

    function kartlarim() {
        const alan = document.getElementById('dynamicContent');
        alan.innerHTML = `
            <div class="cards-container">
                <div class="bank-card">
                    <div class="card-type">kredi seç - Banka Kartı</div>
                    <div class="card-number">**** **** **** 1903</div>
                </div>
                <div class="credit-card">
                    <div class="card-type">kredi seç - Kredi Kartı</div>
                    <div class="card-number">**** **** **** 2026</div>
                </div>
            </div>
        `;
    }

    function faturaOde() {
        if (bakiye >= 4000) {
            bakiye -= 4000;
            document.getElementById('bakiyeText').innerText = bakiyeFormatla(bakiye);
            acPopup('success', 'Fatura Tahsil Edildi', 'Güncel dönem kurumsal fatura borcunuz olan <strong>4.000,00 ₺</strong> başarıyla ödenmiştir.');
        } else {
            alert("Fatura tutarı (4.000,00 ₺) için hesabınızda yeterli bakiye bulunmamaktadır.");
        }
    }

    function kapat() {
        document.getElementById('popupOverlay').style.display = 'none';
    }
</script>
</body>
</html>
