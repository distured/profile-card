# Profil Kartı Sayfası Tasarımı

## Genel Bakış
Bu tasarım, HTML, CSS ve JavaScript kullanarak modern, responsive ve interaktif bir profil kartı sayfası oluşturmayı amaçlamaktadır. Sayfa, kullanıcı bilgilerini şık ve profesyonel bir şekilde sergilemeyi hedeflemektedir.

## Teknoloji Yığını
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Modern CSS (Flexbox, Grid, Animasyonlar)
- **Responsive Design**: Media Queries
- **Icons**: Font Awesome veya SVG iconları

## Component Mimarisi

### Ana Bileşenler

#### 1. Profil Kartı Container
```
ProfileCard
├── ProfileHeader
│   ├── ProfileImage
│   ├── ProfileInfo
│   └── SocialLinks
├── ProfileDetails
│   ├── AboutSection
│   ├── SkillsSection
│   └── ContactSection
└── InteractiveElements
    ├── ThemeToggle
    └── AnimationEffects
```

#### 2. Profil Header Bileşeni
- **Profil Fotoğrafı**: Yuvarlak avatar resmi
- **İsim ve Unvan**: Kullanıcının adı ve meslek unvanı
- **Sosyal Medya Linkleri**: LinkedIn, GitHub, Twitter vb.

#### 3. Profil Detayları Bileşeni
- **Hakkımda Bölümü**: Kısa biyografi
- **Yetenekler**: Skill bar'ları ile görselleştirilmiş
- **İletişim Bilgileri**: Email, telefon, adres

#### 4. İnteraktif Elementler
- **Tema Değiştirici**: Light/Dark mode toggle
- **Hover Efektleri**: Kart üzerinde animasyonlar
- **Responsive Davranışlar**: Farklı ekran boyutları için adaptasyon

## Stil Mimarisi

### CSS Yapısı
```
styles/
├── reset.css           # CSS reset
├── variables.css       # CSS custom properties
├── typography.css      # Font tanımları
├── layout.css          # Ana layout stilleri
├── components.css      # Component-specific stiller
├── animations.css      # Animasyon tanımları
└── responsive.css      # Media queries
```

### Renk Paleti
- **Primary**: #2563eb (Mavi)
- **Secondary**: #10b981 (Yeşil)
- **Accent**: #f59e0b (Turuncu)
- **Background Light**: #f8fafc
- **Background Dark**: #1e293b
- **Text Primary**: #1e293b
- **Text Secondary**: #64748b

### Tipografi
- **Ana Font**: 'Inter', sans-serif
- **Başlık Font**: 'Poppins', sans-serif
- **Font Boyutları**: 
  - Başlık: 2rem (32px)
  - Alt başlık: 1.25rem (20px)
  - Body: 1rem (16px)
  - Caption: 0.875rem (14px)

## JavaScript Mimarisi

### Modül Yapısı
```javascript
// Ana modüller
const ProfileCard = {
    init: function() {},
    setupEventListeners: function() {},
    handleThemeToggle: function() {},
    animateSkillBars: function() {},
    handleResponsive: function() {}
};

const ThemeManager = {
    toggleTheme: function() {},
    saveThemePreference: function() {},
    loadThemePreference: function() {}
};

const AnimationController = {
    observeElements: function() {},
    animateOnScroll: function() {},
    hoverEffects: function() {}
};
```

### İnteraktif Özellikler

#### 1. Tema Değiştirici
```mermaid
graph TD
    A[Kullanıcı Theme Toggle'a Tıklar] --> B[Theme Manager Aktif Olur]
    B --> C{Mevcut Tema?}
    C -->|Light| D[Dark Tema'ya Geç]
    C -->|Dark| E[Light Tema'ya Geç]
    D --> F[CSS Class'ları Güncelle]
    E --> F
    F --> G[LocalStorage'da Kaydet]
    G --> H[Animasyonlu Geçiş]
```

#### 2. Skill Bar Animasyonları
```mermaid
graph LR
    A[Sayfa Yüklenir] --> B[Intersection Observer]
    B --> C[Skill Section Görünür mü?]
    C -->|Evet| D[Animasyon Başlat]
    C -->|Hayır| E[Bekle]
    D --> F[Progress Bar'ları Doldur]
    F --> G[Yüzde Değerlerini Göster]
```

#### 3. Responsive Davranış
```mermaid
graph TD
    A[Ekran Boyutu Değişir] --> B[Media Query Kontrolü]
    B --> C{Breakpoint?}
    C -->|Mobile < 768px| D[Vertical Layout]
    C -->|Tablet 768-1024px| E[Hybrid Layout]
    C -->|Desktop > 1024px| F[Horizontal Layout]
    D --> G[Touch Optimizasyonu]
    E --> H[Balanced Design]
    F --> I[Desktop Enhancements]
```

## Veri Modeli

### Kullanıcı Profil Objesi
```javascript
const userProfile = {
    personalInfo: {
        name: "string",
        title: "string",
        bio: "string",
        avatar: "string",
        location: "string"
    },
    contact: {
        email: "string",
        phone: "string",
        website: "string"
    },
    social: {
        linkedin: "string",
        github: "string",
        twitter: "string",
        instagram: "string"
    },
    skills: [
        {
            name: "string",
            level: "number", // 0-100
            category: "string"
        }
    ]
};
```

## Test Stratejisi

### Unit Testing
- JavaScript fonksiyonlarının doğru çalışması
- Theme toggle işlevselliği
- Responsive breakpoint testleri
- Animation timing testleri

### Cross-browser Testing
- Chrome, Firefox, Safari, Edge uyumluluğu
- Mobile browser testleri
- Performance optimizasyon testleri

### Accessibility Testing
- WCAG 2.1 AA standartları
- Keyboard navigation
- Screen reader uyumluluğu
- Color contrast ratios

## Performans Optimizasyonları

### CSS Optimizasyonları
- CSS Grid ve Flexbox kullanımı
- Hardware acceleration için transform kullanımı
- Critical CSS inline'lama
- Unused CSS removal

### JavaScript Optimizasyonları
- Event delegation kullanımı
- Debounced scroll events
- Lazy loading for images
- Minimal DOM manipulation

### Image Optimizasyonları
- WebP format desteği
- Responsive images with srcset
- Lazy loading implementation
- SVG icons kullanımı

## Güvenlik Considerations

### Input Sanitization
- XSS koruması için HTML encoding
- URL validation for social links
- Email format validation

### Content Security Policy
- Inline script restrictions
- External resource whitlisting
- Font loading policies

## Browser Uyumluluğu

### Desteklenen Tarayıcılar
- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

### Fallback Strategies
- CSS Grid fallback to Flexbox
- Modern JavaScript features için polyfills
- Progressive enhancement approach

## Deployment Stratejisi

### Static Hosting
- GitHub Pages
- Netlify
- Vercel

### Performance Monitoring
- Lighthouse score optimization
- Core Web Vitals tracking
- Real User Monitoring (RUM)