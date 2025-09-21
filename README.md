<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ürün Vitrini</title>
    <style>
        /* Genel Sayfa Stilleri */
        :root {
            --primary-color: #3498db; /* Ana Renk - Mavi */
            --secondary-color: #2c3e50; /* Koyu Renk */
            --background-color: #ecf0f1; /* Arka Plan Rengi */
            --surface-color: #ffffff;   /* Kart Rengi */
            --text-color: #34495e;       /* Yazı Rengi */
            --shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            background-color: var(--background-color);
            color: var(--text-color);
        }

        /* Üst Kısım (Header) */
        header {
            background-color: var(--secondary-color);
            color: white;
            padding: 20px 40px;
            text-align: center;
            box-shadow: var(--shadow);
        }

        header h1 {
            margin: 0;
            font-size: 2.5em;
        }

        /* Ana İçerik Alanı */
        .container {
            max-width: 1200px;
            margin: 30px auto;
            padding: 0 20px;
        }

        /* Ürün Ekleme Formu */
        .add-product-form {
            background-color: var(--surface-color);
            padding: 30px;
            border-radius: 12px;
            box-shadow: var(--shadow);
            margin-bottom: 40px;
        }
        
        .add-product-form h2 {
            margin-top: 0;
            text-align: center;
            color: var(--primary-color);
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
        }

        .form-group input {
            width: 100%;
            padding: 12px;
            border: 1px solid #bdc3c7;
            border-radius: 8px;
            font-size: 1em;
            box-sizing: border-box;
        }

        .add-btn {
            display: block;
            width: 100%;
            padding: 15px;
            font-size: 1.2em;
            font-weight: bold;
            color: white;
            background-color: var(--primary-color);
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: background-color 0.3s ease;
        }

        .add-btn:hover {
            background-color: #2980b9;
        }

        /* Ürün Listesi (Grid) */
        #product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 30px;
        }

        .product-card {
            background-color: var(--surface-color);
            border-radius: 12px;
            box-shadow: var(--shadow);
            overflow: hidden;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
        }

        .product-card img {
            width: 100%;
            height: 200px;
            object-fit: cover; /* Resimlerin orantılı kalmasını sağlar */
        }

        .product-card-body {
            padding: 20px;
        }

        .product-card h3 {
            margin: 0 0 10px 0;
            font-size: 1.4em;
        }

        .product-card .price {
            font-size: 1.5em;
            font-weight: bold;
            color: var(--primary-color);
        }

        /* Mobil Uyum */
        @media (max-width: 600px) {
            header {
                padding: 15px 20px;
            }
            header h1 {
                font-size: 1.8em;
            }
            #product-grid {
                grid-template-columns: 1fr; /* Mobilde tek sütun */
            }
        }
    </style>
</head>
<body>

    <header>
        <h1>Modern Vitrin</h1>
    </header>

    <div class="container">
        <!-- Ürün Ekleme Formu -->
        <div class="add-product-form">
            <h2>Vitrininize Yeni Ürün Ekleyin</h2>
            <form id="product-form">
                <div class="form-group">
                    <label for="product-name">Ürün Adı</label>
                    <input type="text" id="product-name" placeholder="Örn: Kablosuz Kulaklık" required>
                </div>
                <div class="form-group">
                    <label for="product-price">Fiyat (₺)</label>
                    <input type="number" id="product-price" placeholder="Örn: 499" required>
                </div>
                <div class="form-group">
                    <label for="product-image">Resim URL'si</label>
                    <input type="url" id="product-image" placeholder="https://.../resim.jpg" required>
                </div>
                <button type="submit" class="add-btn">Ürünü Vitrine Ekle</button>
            </form>
        </div>

        <!-- Ürünlerin Gösterileceği Alan -->
        <div id="product-grid">
            <!-- Örnek ürünler JavaScript ile eklenecek -->
        </div>
    </div>

    <script>
        // DOM Elementlerini seçme
        const productForm = document.getElementById('product-form');
        const productNameInput = document.getElementById('product-name');
        const productPriceInput = document.getElementById('product-price');
        const productImageInput = document.getElementById('product-image');
        const productGrid = document.getElementById('product-grid');

        // Sayfa ilk yüklendiğinde görünecek örnek ürünler
        const initialProducts = [
            {
                name: 'Akıllı Saat',
                price: 1250,
                image: 'https://images.unsplash.com/photo-1546868871-7041f2a55e12?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=MnwzNTc5fDB8MXxzZWFyY2h8NXx8c21hcnR3YXRjaHwxfHwxfHwxNjI2OTU2MDI0&ixlib=rb-1.2.1&q=80&w=400'
            },
            {
                name: 'Kahve Makinesi',
                price: 890,
                image: 'https://images.unsplash.com/photo-1565452344012-75213656372b?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=MnwzNTc5fDB8MXxzZWFyY2h8NHx8Y29mZmVlJTIwbWFjaGluZXwxfHwxfHwxNjI2OTU2MTI4&ixlib=rb-1.2.1&q=80&w=400'
            },
            {
                name: 'Modern Sırt Çantası',
                price: 550,
                image: 'https://images.unsplash.com/photo-1553062407-98eeb6e0e5c8?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=MnwzNTc5fDB8MXxzZWFyY2h8Mnx8YmFja3BhY2t8MXx8MXx8MTYyNjk1NjE5MQ&ixlib=rb-1.2.1&q=80&w=400'
            }
        ];

        // Vitrine ürün ekleyen fonksiyon
        function addProductToGrid(name, price, image) {
            // Yeni ürün kartı için bir div oluştur
            const productCard = document.createElement('div');
            productCard.className = 'product-card';

            // Kartın içeriğini HTML olarak ayarla
            productCard.innerHTML = `
                <img src="${image}" alt="${name}">
                <div class="product-card-body">
                    <h3>${name}</h3>
                    <div class="price">${price} ₺</div>
                </div>
            `;
            
            // Oluşturulan kartı grid'in başına ekle (yeni ürünler en üstte görünsün)
            productGrid.prepend(productCard);
        }

        // Form gönderildiğinde çalışacak olay dinleyicisi
        productForm.addEventListener('submit', (e) => {
            e.preventDefault(); // Sayfanın yeniden yüklenmesini engelle

            // Formdaki değerleri al
            const name = productNameInput.value.trim();
            const price = productPriceInput.value;
            const image = productImageInput.value.trim();

            // Değerler boş mu diye kontrol et
            if (!name || !price || !image) {
                alert('Lütfen tüm alanları doldurun!');
                return;
            }

            // Yeni ürünü vitrine ekle
            addProductToGrid(name, price, image);

            // Formu temizle
            productForm.reset();
        });
        
        // Başlangıç ürünlerini sayfaya yükle
        initialProducts.forEach(product => {
            addProductToGrid(product.name, product.price, product.image);
        });

    </script>
</body>
</html>
