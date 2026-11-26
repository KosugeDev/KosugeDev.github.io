<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KosugeDev - Independent Game Developer</title>
    <meta name="google-site-verification" content="etKgloN2OGn6TWaRRwwT6mGRM2udqVC9HcwxUWYcNAc" />
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background-color: #0d1117;
            color: #c9d1d9;
            text-align: center;
            padding: 50px 20px;
        }
        h1 { color: #58a6ff; }
        a {
            color: #58a6ff;
            text-decoration: none;
            border: 1px solid #30363d;
            padding: 10px 20px;
            border-radius: 6px;
            display: inline-block;
            margin-top: 20px;
        }
        a:hover { background-color: #161b22; }
    </style>
</head>
<body>
    <h1>KosugeDev</h1>
    <p>Independent Mobile Game & Systems Developer</p>
    <a href="https://play.google.com/store/apps/dev?id=5376851216452922852">Google Play Store</a>
</body>
</html>



<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KosugeDev — Mobile Game & Systems Developer</title>
    <meta name="google-site-verification" content="..." />
    <style>
        :root {
            --bg-main: #0d1117;
            --bg-card: #161b22;
            --bg-card-hover: #1c2128;
            --border: #30363d;
            --border-hover: #58a6ff;
            --text-primary: #f0f6fc;
            --text-secondary: #8b949e;
            --accent: #58a6ff;
            --accent-subtle: rgba(88, 166, 255, 0.12);
            --tag-bg: rgba(110, 118, 129, 0.15);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg-main);
            color: var(--text-primary);
            line-height: 1.6;
            padding: 60px 20px;
        }

        .container {
            max-width: 920px;
            margin: 0 auto;
        }

        /* Header / Hero */
        header {
            text-align: left;
            padding-bottom: 40px;
            border-bottom: 1px solid var(--border);
            margin-bottom: 40px;
        }

        .badge-status {
            display: inline-block;
            font-size: 0.78rem;
            font-weight: 600;
            color: var(--accent);
            background: var(--accent-subtle);
            border: 1px solid rgba(88, 166, 255, 0.3);
            padding: 4px 12px;
            border-radius: 999px;
            margin-bottom: 14px;
            letter-spacing: 0.3px;
        }

        h1 {
            font-size: 2.4rem;
            font-weight: 700;
            letter-spacing: -0.5px;
            margin-bottom: 10px;
            color: var(--text-primary);
        }

        .subtitle {
            font-size: 1.1rem;
            color: var(--text-secondary);
            max-width: 640px;
            margin-bottom: 24px;
        }

        .social-links {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            font-size: 0.9rem;
            font-weight: 500;
            padding: 9px 18px;
            border-radius: 6px;
            text-decoration: none;
            transition: all 0.18s ease;
        }

        .btn-primary {
            background-color: var(--accent);
            color: #0d1117;
            font-weight: 600;
        }

        .btn-primary:hover {
            opacity: 0.9;
            transform: translateY(-1px);
        }

        .btn-secondary {
            background-color: var(--bg-card);
            color: var(--text-primary);
            border: 1px solid var(--border);
        }

        .btn-secondary:hover {
            border-color: var(--text-secondary);
            background-color: var(--bg-card-hover);
            transform: translateY(-1px);
        }

        /* Section Title */
        .section-title {
            font-size: 1.15rem;
            font-weight: 600;
            color: var(--text-primary);
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        /* Projects Grid */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-bottom: 48px;
        }

        .card {
            background-color: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 10px;
            padding: 24px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: border-color 0.2s ease, transform 0.2s ease, background-color 0.2s ease;
        }

        .card:hover {
            border-color: var(--border-hover);
            background-color: var(--bg-card-hover);
            transform: translateY(-3px);
        }

        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            gap: 12px;
            margin-bottom: 10px;
        }

        .card-title {
            font-size: 1.15rem;
            font-weight: 600;
            color: var(--text-primary);
        }

        .platform-pill {
            font-size: 0.72rem;
            font-weight: 600;
            padding: 3px 9px;
            border-radius: 999px;
            background: var(--tag-bg);
            color: var(--text-secondary);
            white-space: nowrap;
            border: 1px solid var(--border);
        }

        .card-desc {
            font-size: 0.92rem;
            color: var(--text-secondary);
            margin-bottom: 18px;
        }

        .tags {
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
            margin-bottom: 20px;
        }

        .tag {
            font-size: 0.75rem;
            color: var(--accent);
            background: var(--accent-subtle);
            padding: 3px 8px;
            border-radius: 5px;
            font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
        }

        .card-links {
            display: flex;
            gap: 14px;
            padding-top: 14px;
            border-top: 1px solid var(--border);
            font-size: 0.86rem;
        }

        .card-links a {
            color: var(--accent);
            text-decoration: none;
            font-weight: 500;
        }

        .card-links a:hover {
            text-decoration: underline;
        }

        /* Footer */
        footer {
            text-align: center;
            color: var(--text-secondary);
            font-size: 0.85rem;
            padding-top: 28px;
            border-top: 1px solid var(--border);
        }

        @media (max-width: 600px) {
            h1 { font-size: 1.9rem; }
            body { padding: 36px 16px; }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <span class="badge-status">Indie Game & Desktop Systems Developer</span>
            <h1>KosugeDev</h1>
            <p class="subtitle">
                Building performance-oriented 3D mobile games in Unity and lightweight native Windows applications in C# / .NET.
            </p>
            <div class="social-links">
                <a href="YOUR_GOOGLE_PLAY_DEVELOPER_URL" class="btn btn-primary" target="_blank" rel="noopener">
                    Google Play Store
                </a>
                <a href="https://github.com/KosugeDev" class="btn btn-secondary" target="_blank" rel="noopener">
                    GitHub Profile
                </a>
            </div>
        </header>

        <main>
            <h2 class="section-title">Featured Projects</h2>
            <div class="projects-grid">

                <!-- Project 1: Time Breaker -->
                <article class="card">
                    <div>
                        <div class="card-header">
                            <h3 class="card-title">Time Breaker: Action & Runner</h3>
                            <span class="platform-pill">Android</span>
                        </div>
                        <p class="card-desc">
                            3D auto-runner and hack-and-slash action game featuring time-rewind dash mechanics, 8 elemental sword skills, and custom binary save architecture.
                        </p>
                        <div class="tags">
                            <span class="tag">Unity</span>
                            <span class="tag">C#</span>
                            <span class="tag">Kd-Tree</span>
                            <span class="tag">Mobile Optimization</span>
                        </div>
                    </div>
                    <div class="card-links">
                        <a href="YOUR_TIME_BREAKER_PLAY_STORE_URL" target="_blank" rel="noopener">Google Play →</a>
                        <a href="https://github.com/KosugeDev/YOUR_TIME_BREAKER_REPO" target="_blank" rel="noopener">Architecture →</a>
                    </div>
                </article>

                <!-- Project 2: ZeroLag IPTV -->
                <article class="card">
                    <div>
                        <div class="card-header">
                            <h3 class="card-title">ZeroLag IPTV</h3>
                            <span class="platform-pill">Windows x64</span>
                        </div>
                        <p class="card-desc">
                            Lightweight dual-engine Windows desktop IPTV player built with WebView2 and LibVLCSharp for sub-second startup, UI virtualization, and instant zapping.
                        </p>
                        <div class="tags">
                            <span class="tag">C#</span>
                            <span class="tag">WPF (.NET)</span>
                            <span class="tag">WebView2</span>
                            <span class="tag">LibVLC</span>
                        </div>
                    </div>
                    <div class="card-links">
                        <a href="https://github.com/KosugeDev/zero-lag-iptv/releases/latest" target="_blank" rel="noopener">Download →</a>
                        <a href="https://github.com/KosugeDev/zero-lag-iptv" target="_blank" rel="noopener">Overview →</a>
                    </div>
                </article>

                <!-- Project 3: Bekirin Gazabı -->
                <article class="card">
                    <div>
                        <div class="card-header">
                            <h3 class="card-title">Bekirin Gazabı</h3>
                            <span class="platform-pill">Android</span>
                        </div>
                        <p class="card-desc">
                            Indie mobile action experience published on Google Play with Google Play Games on PC support and optimized low-overhead rendering.
                        </p>
                        <div class="tags">
                            <span class="tag">Unity</span>
                            <span class="tag">C#</span>
                            <span class="tag">Android</span>
                        </div>
                    </div>
                    <div class="card-links">
                        <a href="YOUR_BEKIRIN_GAZABI_PLAY_STORE_URL" target="_blank" rel="noopener">Google Play →</a>
                    </div>
                </article>

                <!-- Project 4: Zikirmatik 3D -->
                <article class="card">
                    <div>
                        <div class="card-header">
                            <h3 class="card-title">Zikirmatik 3D</h3>
                            <span class="platform-pill">Android</span>
                        </div>
                        <p class="card-desc">
                            3D interactive counter application featuring customizable themes, environments, and multi-language localization.
                        </p>
                        <div class="tags">
                            <span class="tag">Unity 3D</span>
                            <span class="tag">C#</span>
                            <span class="tag">Localization</span>
                        </div>
                    </div>
                    <div class="card-links">
                        <a href="YOUR_ZIKIRMATIK_PLAY_STORE_URL" target="_blank" rel="noopener">Google Play →</a>
                    </div>
                </article>

            </div>
        </main>

        <footer>
            <p>© 2026 KosugeDev · Built with clean HTML & CSS</p>
        </footer>
    </div>
</body>
</html>
