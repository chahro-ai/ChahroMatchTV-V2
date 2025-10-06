:root {
    --primary-blue: #0A84FF; --success-green: #34C759; --warning-orange: #FF9F0A;
    --primary-bg: #000000; --secondary-bg: #1C1C1E; --glass-tint: rgba(28, 28, 30, 0.8);
    --border-color: rgba(84, 84, 88, 0.5); --text-primary: #FFFFFF; --text-secondary: #EBEBF599;
    --shadow-soft: 0 15px 45px rgba(0, 0, 0, 0.4);
    --font-family: 'Cairo', sans-serif; --transition-fast: 0.3s ease;
    --transition-smooth: 0.5s cubic-bezier(0.2, 0.8, 0.2, 1); --border-radius: 20px; --sidebar-width: 260px;
}

body.light-theme {
    --primary-bg: #F2F2F7; --secondary-bg: #FFFFFF; --glass-tint: rgba(249, 249, 249, 0.85);
    --border-color: rgba(60, 60, 67, 0.2); --text-primary: #000000; --text-secondary: #3C3C4399;
    --shadow-soft: 0 15px 45px rgba(0, 0, 0, 0.1);
}

/* --- Global Styles & Reset --- */
* { margin: 0; padding: 0; box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
    font-family: var(--font-family); background-color: var(--primary-bg); color: var(--text-primary);
    transition: background-color var(--transition-fast), color var(--transition-fast);
}
body.sidebar-open, body.modal-open { overflow: hidden; }

/* --- Animated Background --- */
.background-container { position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: -1; background: linear-gradient(-45deg, #0a1a2e, #1a0a2e, #000, #0A84FF); background-size: 400% 400%; animation: gradientBG 20s ease infinite; }
@keyframes gradientBG { 0% { background-position: 0% 50%; } 50% { background-position: 100% 50%; } 100% { background-position: 0% 50%; } }
body.light-theme .background-container { display: none; }

.page-content { 
    transition: margin-right var(--transition-smooth);
    perspective: 2000px; /* Added for 3D scroll effect */
}

/* --- Reusable Components --- */
.container { max-width: 1100px; margin: 0 auto; padding: 0 20px; }
.section { 
    padding: 100px 0;
    transform-style: preserve-3d; /* Added for 3D scroll effect */
    transition: transform 0.6s cubic-bezier(0.2, 0.8, 0.2, 1); /* Smooth transition for scroll effect */
}
.section-title { font-size: 2.8rem; font-weight: 800; text-align: center; margin-bottom: 15px; color: var(--text-primary); }
.section-subtitle { font-size: 1.1rem; text-align: center; color: var(--text-secondary); max-width: 600px; margin: 0 auto 60px auto; line-height: 1.7; }
.cta-button {
    display: inline-flex; align-items: center; justify-content: center; gap: 12px;
    padding: 15px 30px; background: var(--primary-blue); color: white; text-decoration: none;
    font-size: 1.1rem; font-weight: 700; border-radius: 12px; border: none; cursor: pointer;
    transition: all var(--transition-fast); box-shadow: 0 8px 25px rgba(10, 132, 255, 0.25);
}
.cta-button:hover { transform: translateY(-4px); box-shadow: 0 12px 30px rgba(10, 132, 255, 0.4); }
.cta-button.secondary { background-color: var(--secondary-bg); border: 1px solid var(--border-color); box-shadow: none; color: var(--text-primary); }
.cta-button.secondary:hover { background-color: var(--border-color); box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2); }
.cta-button[data-locked="true"] { background: #48484a; color: var(--text-secondary); cursor: not-allowed; box-shadow: none; }
body.light-theme .cta-button[data-locked="true"] { background: #d1d1d6; }
.cta-button[data-locked="true"]:hover { transform: none; box-shadow: none; }

/* --- Header --- */
.header {
    position: fixed; top: 0; width: 100%; padding: 15px 0; z-index: 100;
    background: var(--glass-tint); backdrop-filter: blur(20px); -webkit-backdrop-filter: blur(20px);
    border-bottom: 1px solid var(--border-color); transition: all var(--transition-smooth); right: 0;
}
.header .container { display: flex; justify-content: space-between; align-items: center; }
.header-left { display: flex; align-items: center; gap: 20px; }
.logo { text-decoration: none; }
.logo img { height: 40px; vertical-align: middle; } /* Logo Image Style */
.menu-toggle { display: none; background: none; border: none; color: var(--text-primary); cursor: pointer; }

/* --- Sidebar --- */
.sidebar {
    position: fixed; top: 0; right: -100%; width: var(--sidebar-width); height: 100vh;
    background: var(--glass-tint); backdrop-filter: blur(25px); -webkit-backdrop-filter: blur(25px);
    border-left: 1px solid var(--border-color); z-index: 200; padding: 40px 20px;
    transition: right var(--transition-smooth); display: flex; flex-direction: column;
}
.sidebar .logo { text-align: center; margin-bottom: 50px; }
.sidebar .logo img { height: 60px; } /* Sidebar Logo Image Style */
.sidebar-nav { list-style: none; width: 100%; flex-grow: 1; overflow-y: auto; }
.sidebar-nav a { display: flex; align-items: center; gap: 15px; padding: 15px 20px; color: var(--text-secondary); text-decoration: none; font-weight: 700; border-radius: 12px; transition: all var(--transition-fast); }
.sidebar-nav a:hover { color: var(--text-primary); background-color: rgba(120, 120, 128, 0.2); }
.sidebar-nav a.active { color: var(--primary-blue); background-color: rgba(10, 132, 255, 0.15); }
.sidebar-nav i { width: 22px; height: 22px; flex-shrink: 0; }
.sidebar-footer { text-align: center; flex-shrink: 0; padding-top: 20px; }
.theme-switcher { display: flex; justify-content: center; align-items: center; gap: 10px; background-color: var(--secondary-bg); border-radius: 25px; padding: 5px; border: 1px solid var(--border-color); }
.theme-btn { background: none; border: none; padding: 8px 15px; border-radius: 20px; cursor: pointer; color: var(--text-secondary); transition: all var(--transition-fast); display: flex; align-items: center; }
.theme-btn.active { background-color: var(--primary-blue); color: #fff; box-shadow: 0 2px 10px rgba(10, 132, 255, 0.3); }
.changelog-link { display: block; margin-top: 20px; color: var(--text-secondary); font-size: 0.9rem; cursor: pointer; text-decoration: underline; }

/* --- Hero Section --- */
#hero{display:flex;align-items:center;justify-content:center;min-height:100vh;text-align:center;padding-top:100px}.hero-content{max-width:800px}#hero .hero-title{font-size:4rem;font-weight:800;line-height:1.2;margin-bottom:20px;background:-webkit-linear-gradient(45deg,var(--primary-blue),var(--text-primary));-webkit-background-clip:text;-webkit-text-fill-color:transparent}#hero .hero-subtitle{font-size:1.2rem;color:var(--text-secondary);margin-bottom:40px;line-height:1.8}.hero-buttons{display:flex;flex-direction:column;align-items:center;gap:20px}
.hero-mockup {
    perspective: 1000px; /* Create 3D space for the image */
}
.hero-mockup img{
    max-width:80%;
    margin-top:50px;
    filter:drop-shadow(0 30px 50px rgba(0,0,0,.5));
    border-radius:20px;
    transition: transform 0.4s cubic-bezier(0.2, 0.8, 0.2, 1); /* Smooth transition for 3D effect */
    animation: float-animation 6s ease-in-out infinite;
}

@keyframes float-animation {
    0% { transform: translateY(0px) rotateX(0) rotateY(0); }
    50% { transform: translateY(-20px) rotateX(0) rotateY(0); }
    100% { transform: translateY(0px) rotateX(0) rotateY(0); }
}

/* --- Features Section --- */
.features-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:25px}.feature-card{background:var(--glass-tint);padding:25px;border-radius:var(--border-radius);border:1px solid var(--border-color);text-align:center;transition:transform var(--transition-fast),box-shadow var(--transition-fast); transform-style: preserve-3d;}.feature-card:hover{transform:translateY(-10px);box-shadow:var(--shadow-soft)}.feature-icon{width:50px;height:50px;margin:0 auto 15px;background:rgba(10,132,255,.1);border-radius:50%;display:flex;align-items:center;justify-content:center;color:var(--primary-blue)}.feature-icon i{width:24px;height:24px}.feature-card h3{font-size:1.2rem;font-weight:700;margin-bottom:8px; color: var(--text-primary);}.feature-card p{font-size:.9rem;color:var(--text-secondary);line-height:1.6}

/* Video Showcase Section */
#showcase { text-align: center; }
#showcase video {
     background-color: #000;
     object-fit: contain; /* Prevents poster image from stretching */
}

/* Other sections, modals, animations, responsiveness... */
#stats{background-color:rgba(10,132,255,.05);body.light-theme &{background-color:var(--secondary-bg)}}.stats-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:30px;max-width:600px;margin-left:auto;margin-right:auto;}.stat-item{text-align:center}.stat-item i{font-size:2.5rem;color:var(--primary-blue);margin-bottom:15px;display:block}.stat-number{font-size:3rem;font-weight:800;color:var(--text-primary)}.stat-label{font-size:1rem;color:var(--text-secondary)}.testimonial-slider{position:relative;max-width:800px;margin:0 auto;overflow:hidden}.testimonial-slides{display:flex;transition:transform var(--transition-smooth)}.testimonial-card{flex:0 0 100%;background:var(--glass-tint);border:1px solid var(--border-color);padding:30px;border-radius:var(--border-radius);text-align:center}.testimonial-card p{font-size:1.1rem;line-height:1.7;margin-bottom:20px;color:var(--text-secondary)}.testimonial-author{font-weight:700;font-size:1rem;color:var(--text-primary)}.slider-nav{position:absolute;top:50%;width:100%;display:flex;justify-content:space-between;transform:translateY(-50%);padding:0 10px;pointer-events:none}.slider-btn{background:rgba(0,0,0,.3);border:1px solid var(--border-color);color:var(--text-primary);border-radius:50%;width:44px;height:44px;cursor:pointer;pointer-events:auto}.install-steps{display:flex;flex-direction:column;align-items:center;gap:40px;position:relative}.install-step{display:flex;align-items:center;gap:30px;width:100%;max-width:600px;background:var(--glass-tint);padding:25px;border-radius:var(--border-radius);border:1px solid var(--border-color)}.step-number{font-size:2rem;font-weight:800;color:var(--primary-blue);min-width:50px;text-align:center}.step-details h3{font-size:1.3rem;margin-bottom:5px;color:var(--text-primary)}.step-details p{color:var(--text-secondary);line-height:1.6}.faq-accordion{max-width:800px;margin:0 auto}.faq-item{background:var(--secondary-bg);border-radius:12px;margin-bottom:10px;border:1px solid var(--border-color);overflow:hidden}.faq-question{width:100%;padding:20px;display:flex;justify-content:space-between;align-items:center;cursor:pointer;background:none;border:none;color:var(--text-primary);font-size:1.1rem;font-weight:700;font-family:var(--font-family)}.faq-question i{transition:transform var(--transition-fast);color:var(--primary-blue)}.faq-item.active .faq-question i{transform:rotate(180deg)}.faq-answer{max-height:0;overflow:hidden;transition:max-height .4s ease-out,padding .4s ease-out}.faq-answer p{padding:0 20px 20px 20px;color:var(--text-secondary);line-height:1.7}.devices-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:30px;max-width:800px;margin:auto}.device-item{text-align:center;background:var(--secondary-bg);padding:30px;border-radius:var(--border-radius);border:1px solid var(--border-color)}.device-item i{font-size:3rem;color:var(--primary-blue);margin-bottom:15px;display:block}.device-item h3{font-size:1.2rem;color:var(--text-primary)}.footer{background-color:#0c0c0d;padding:60px 0;border-top:1px solid var(--border-color);text-align:center;body.light-theme &{background-color:#e5e5ea}}.footer .logo{margin-bottom:20px;display:inline-block}.footer p{color:var(--text-secondary)}.modal-overlay{position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,.6);backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);z-index:1000;display:flex;align-items:center;justify-content:center;opacity:0;visibility:hidden;transition:opacity var(--transition-fast),visibility var(--transition-fast)}.modal-overlay.visible{opacity:1;visibility:visible}.modal-content{background:var(--glass-tint);border:1px solid var(--border-color);border-radius:var(--border-radius);padding:40px;width:90%;max-width:500px;text-align:center;transform:scale(.9);transition:transform var(--transition-fast)}.modal-overlay.visible .modal-content{transform:scale(1)}.modal-close-btn{position:absolute;top:15px;left:15px;background:rgba(120,120,128,.2);border:none;color:var(--text-primary);border-radius:50%;width:36px;height:36px;cursor:pointer;display:flex;align-items:center;justify-content:center}.modal-state{display:none}.modal-state.active{display:block}#modal-state-loading .loading-icon{width:60px;height:60px;color:var(--primary-blue);margin:0 auto 20px;animation:spin 1.5s linear infinite}@keyframes spin{from{transform:rotate(0)}to{transform:rotate(360deg)}}.modal-title{font-size:1.8rem;margin-bottom:10px;color:var(--text-primary)}.modal-text{color:var(--text-secondary);font-size:1rem;line-height:1.6}.progress-bar-container{width:100%;height:8px;background:var(--secondary-bg);border-radius:4px;margin-top:25px;overflow:hidden;border:1px solid var(--border-color)}.progress-bar-fill{width:0;height:100%;background:linear-gradient(90deg,var(--primary-blue),var(--success-green));border-radius:4px;animation:fill-progress 10s linear forwards}@keyframes fill-progress{from{width:0}to{width:100%}}#modal-state-success .success-icon{width:60px;height:60px;color:var(--success-green);margin:0 auto 20px}.code-display{background:var(--secondary-bg);border:1px dashed var(--border-color);padding:20px;border-radius:12px;margin:25px 0;font-size:1.4rem;font-weight:700;letter-spacing:2px;color:var(--success-green)}#alert-modal .alert-icon{width:60px;height:60px;color:var(--warning-orange);margin:0 auto 20px}#back-to-top-btn{position:fixed;bottom:20px;left:20px;background:var(--primary-blue);color:white;width:44px;height:44px;border-radius:50%;display:flex;align-items:center;justify-content:center;cursor:pointer;opacity:0;visibility:hidden;transition:all var(--transition-fast);z-index:99}.back-to-top-btn.visible{opacity:1;visibility:visible}.fade-in-section{opacity:0;transform:translateY(40px);transition:opacity var(--transition-smooth),transform var(--transition-smooth)}.fade-in-section.is-visible{opacity:1;transform:translateY(0)}.shake-animation{animation:shake .8s cubic-bezier(.36,.07,.19,.97) both}@keyframes shake{10%,90%{transform:translate3d(-1px,0,0)}20%,80%{transform:translate3d(2px,0,0)}30%,50%,70%{transform:translate3d(-4px,0,0)}40%,60%{transform:translate3d(4px,0,0)}}
.modal-buttons { display: flex; flex-wrap: wrap; gap: 10px; justify-content: center; margin-top: 25px; }
@media (min-width:1200px){.page-content{margin-right:var(--sidebar-width)}.header{width:calc(100% - var(--sidebar-width));right:var(--sidebar-width)}.sidebar{right:0}}@media (max-width:1199px){.menu-toggle{display:block}.header-left{flex-grow:1}body.sidebar-open .sidebar{right:0}body.sidebar-open .sidebar-overlay{position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,.5);z-index:199}}@media (max-width:768px){.section-title{font-size:2.2rem}#hero .hero-title{font-size:2.8rem}.header .cta-button{display:none}.install-step{flex-direction:column;text-align:center}.hero-buttons{flex-direction:column;align-items:stretch}.stats-grid,.devices-grid{grid-template-columns:1fr 1fr}}