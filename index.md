<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Image Gallery</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/lightbox2/2.11.3/css/lightbox.min.css" rel="stylesheet">
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        main {
            width: 100%;
            max-width: 1100px;
        }
        h1 {
            color: #333;
        }
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 20px;
            max-width: 1000px;
            width: 100%;
        }
        .gallery-item {
            position: relative;
            text-align: center;
        }
        .gallery img {
            width: 100%;
            height: auto;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            transition: transform 0.2s;
        }
        .gallery img:hover {
            transform: scale(1.30);
        }
        .caption {
            position: absolute;
            bottom: 8px;
            left: 50%;
            transform: translateX(-50%);
            background-color: rgba(0, 0, 0, 0.5);
            color: white;
            padding: 5px 10px;
            border-radius: 8px;
            font-size: 14px;
            max-width: 90%;
            white-space: pre-line;
        }
        @media (max-width: 600px) {
            .gallery {
                grid-template-columns: 1fr;
            }
            main {
                padding: 0 5px;
            }
        }
    </style>
</head>
<body>
    <main>
        <h1>Gilbertine Weekend Away - Isle of Wight 2026</h1>
        <p>For the Gilbertine Lab, weekend away 2026, we headed to Sandown on the Isle of Wight to see Osbourne house, walk to the needles, escape from a room, and go on a ferry.</p>
        <section class="gallery">
            <figure class="gallery-item">
                <a href="images/TripIoW2026/1a.jpg" data-lightbox="gallery" data-title="On the Ferry">
                    <img src="images/TripIoW2026/1a.jpg" alt="On the Ferry" loading="lazy">
                </a>
                <figcaption class="caption">On the Ferry</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/TripIoW20261c.jpg" data-lightbox="gallery" data-title="Osbourne House">
                    <img src="images/v/1c.jpg" alt="Osbourne House" loading="lazy">
                </a>
                <figcaption class="caption">Osbourne House</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/TripIoW2026/1c1.jpg" data-lightbox="gallery" data-title="Walking to the beach">
                    <img src="images/TripIoW2026/1c1.jpg" alt="Walking to the beach" loading="lazy">
                </a>
                <figcaption class="caption">Walking to the beach</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/TripIoW2026/1d.jpg" data-lightbox="gallery" data-title="Gilbertines">
                    <img src="images/TripIoW2026/1d.jpg" alt="Gilbertines" loading="lazy">
                </a>
                <figcaption class="caption">Gilbertines</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/TripIoW2026/1f.jpg" data-lightbox="gallery" data-title="Gilbertines">
                    <img src="images/TripIoW2026/1f.jpg" alt="Gilbertines" loading="lazy">
                </a>
                <figcaption class="caption">Gilbertines</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/TripIoW2026/2a.jpg" data-lightbox="gallery" data-title="TXu">
                    <img src="images/TripIoW2026/2a.jpg" alt="Xu" loading="lazy">
                </a>
                <figcaption class="caption">Xu</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/TripIoW2026/2b.jpg" data-lightbox="gallery" data-title="Will">
                    <img src="images/TripIoW2026/2b.jpg" alt="Will" loading="lazy">
                </a>
                <figcaption class="caption">Will</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/TripIoW2026/3.jpg" data-lightbox="gallery" data-title="Adrienne and Mona">
                    <img src="images/TripIoW2026/3.jpg" alt="On Tennyson Way="lazy">
                </a>
                <figcaption class="caption">Adrienne and Mona</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/TripIoW2026/4.jpg" data-lightbox="gallery" data-title="Needles">
                    <img src="images/TripIoW2026/4.jpg" alt="Needles" loading="lazy">
                </a>
                <figcaption class="caption">Needles</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/TripIoW2026/4a.jpg" data-lightbox="gallery" data-title="Gilbertines">
                    <img src="images/TripIoW2026/4a.jpg" alt="Gilbertines" loading="lazy">
                </a>
                <figcaption class="caption">Gilbertines</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/TripIoW2026/4b.jpg" data-lightbox="gallery" data-title="Needles">
                    <img src="images/TripIoW2026/4b.jpg" alt="Needles" loading="lazy">
                </a>
                <figcaption class="caption">Needles</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/PXL_20240713_195348632.MP.jpg" data-lightbox="gallery" data-title="Needles Battery">
                    <img src="images/PXL_20240713_195348632.MP.jpg" alt="Needles Battery" loading="lazy">
                </a>
                <figcaption class="caption">Needles Battery</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/TripIoW2026/5.jpg" data-lightbox="gallery" data-title="Escape room">
                    <img src="images/TripIoW2026/5.jpg" alt="Escape room" loading="lazy">
                </a>
                <figcaption class="caption">Escape room</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/TripIoW2026/7.jpg" data-lightbox="gallery" data-title="BBQ">
                    <img src="images/TripIoW2026/7.jpg" alt="BBQ" loading="lazy">
                </a>
                <figcaption class="caption">BBQ</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/TripIoW2026/11.jpg" data-lightbox="gallery" data-title="Tesco">
                    <img src="images/TripIoW2026/11.jpg" alt="Tesco" loading="lazy">
                </a>
                <figcaption class="caption">Tesco</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/TripIoW2026/11b.jpg" data-lightbox="gallery" data-title="Oberon">
                    <img src="images/TripIoW2026/11b.jpg" alt="Oberon" loading="lazy">
                </a>
                <figcaption class="caption">Oberon</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/TripIoW2026/11c.jpg" data-lightbox="gallery" data-title="World Cup">
                    <img src="images/TripIoW2026/11c.jpg" alt="World Cup" loading="lazy">
                </a>
                <figcaption class="caption">World Cup</figcaption>
            </figure>
            <figure class="gallery-item">
                <a href="images/TripIoW2026/11d.jpg" data-lightbox="gallery" data-title="Poetry for neanderthals">
                    <img src="images/TripIoW2026/11d.jpg" alt="Poetry for neanderthals" loading="lazy">
                </a>
                <figcaption class="caption">Poetry for neanderthals</figcaption>
            </figure> 
                        <figure class="gallery-item">
                <a href="images/TripIoW2026/12.jpg" data-lightbox="gallery" data-title="Sandown Beach">
                    <img src="images/TripIoW2026/12.jpg" alt="Sandown Beach" loading="lazy">
                </a>
                <figcaption class="caption">Sandown Beach</figcaption>
            </figure>  
            <figure class="gallery-item">
                <a href="images/TripIoW2026/20a.jpg" data-lightbox="gallery" data-title="Mini golf">
                    <img src="images/TripIoW2026/20a.jpg" alt="Mini golf" loading="lazy">
                </a>
                <figcaption class="caption">Mini golf</figcaption>
            </figure> 
            <figure class="gallery-item">
                <a href="images/TripIoW2026/20b.jpg" data-lightbox="gallery" data-title="In the Sun">
                    <img src="images/TripIoW2026/20b.jpg" alt="In the Sun" loading="lazy">
                </a>
                <figcaption class="caption">In the Sun </figcaption>
            </figure> 
            <figure class="gallery-item">
                <a href="images/TripIoW2026/20c.jpg" data-lightbox="gallery" data-title="Mini golf">
                    <img src="images/TripIoW2026/20c.jpg" alt="Mini golf" loading="lazy">
                </a>
                <figcaption class="caption">Mini golf </figcaption>
            </figure> 
            <figure class="gallery-item">
                <a href="images/TripIoW2026/20d.jpg" data-lightbox="gallery" data-title="Sadegh ">
                    <img src="images/TripIoW2026/20d.jpg" alt="Sadegh" loading="lazy">
                </a>
                <figcaption class="caption">Sadegh </figcaption>
            </figure> 
            <figure class="gallery-item">
                <a href="images/TripIoW2026/20e.jpg" data-lightbox="gallery" data-title="Irene ">
                    <img src="images/TripIoW2026/20e.jpg" alt="Irene" loading="lazy">
                </a>
                <figcaption class="caption">Irene </figcaption>
            </figure> 
            <figure class="gallery-item">
                <a href="images/TripIoW2026/20f.jpg" data-lightbox="gallery" data-title="Xu ">
                    <img src="images/TripIoW2026/20f.jpg" alt="Xu" loading="lazy">
                </a>
                <figcaption class="caption">Xu </figcaption>
            </figure> 
            <figure class="gallery-item">
                <a href="images/TripIoW2026/21.jpg" data-lightbox="gallery" data-title="The Group">
                    <img src="images/TripIoW2026/21.jpg" alt="The Group" loading="lazy">
                </a>
                <figcaption class="caption">The Group</figcaption>
            </figure>                       
        </section>
        <p>Thank you for visiting the gallery!</p>
    </main>
</body>
</html>