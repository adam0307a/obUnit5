---
theme: seriph
background: https://images.unsplash.com/photo-1557804506-669a67965ba0?auto=format&fit=crop&w=1920&q=80
class: text-center
highlighter: shiki
lineNumbers: false
info: |
  ## Organizational Behavior
  Perception and Individual Decision Making
drawings:
  persist: false
transition: slide-left
title: Perception and Individual Decision Making
mdc: true
---

<style>
/* 🎨 Animasyonlar */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
}

@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-50px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes slideInRight {
  from {
    opacity: 0;
    transform: translateX(50px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes float {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-10px);
  }
}

@keyframes glow {
  0%, 100% {
    box-shadow: 0 0 5px rgba(59, 130, 246, 0.5);
  }
  50% {
    box-shadow: 0 0 20px rgba(59, 130, 246, 0.8), 0 0 30px rgba(59, 130, 246, 0.6);
  }
}

@keyframes borderGlow {
  0%, 100% {
    border-color: rgba(59, 130, 246, 0.5);
  }
  50% {
    border-color: rgba(59, 130, 246, 1);
  }
}

@keyframes shine {
  to {
    background-position: 200% center;
  }
}

.fadeInUp {
  animation: fadeInUp 0.6s cubic-bezier(0.4, 0, 0.2, 1) backwards;
}

.pulse {
  animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}

.slideInLeft {
  animation: slideInLeft 0.6s cubic-bezier(0.4, 0, 0.2, 1) backwards;
}

.slideInRight {
  animation: slideInRight 0.6s cubic-bezier(0.4, 0, 0.2, 1) backwards;
}

.float {
  animation: float 3s ease-in-out infinite;
}

.glow {
  animation: glow 2s ease-in-out infinite;
}

/* 🎯 Hover Efektleri */
.hover-lift {
  transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1), box-shadow 0.3s ease;
}

.hover-lift:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
}

.card-3d {
  transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  transform-style: preserve-3d;
}

.card-3d:hover {
  transform: rotateY(5deg) rotateX(5deg);
}

.shine-effect {
  position: relative;
  overflow: hidden;
}

.shine-effect::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
  transition: left 0.5s;
}

.shine-effect:hover::before {
  left: 100%;
}

.interactive-card {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.interactive-card:hover {
  transform: scale(1.05);
  filter: brightness(1.1);
}

/* 🌈 Görsel Efektler */
.text-gradient {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.text-gradient-blue {
  background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.text-gradient-fire {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.glass-effect {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 12px;
}

.neon-text {
  text-shadow: 0 0 10px rgba(59, 130, 246, 0.8),
               0 0 20px rgba(59, 130, 246, 0.6),
               0 0 30px rgba(59, 130, 246, 0.4);
}

.border-animated {
  border: 2px solid transparent;
  background: linear-gradient(#1f2937, #1f2937) padding-box,
              linear-gradient(135deg, #667eea, #764ba2) border-box;
  border-radius: 12px;
  animation: borderGlow 2s ease-in-out infinite;
}

/* Delay variants for staggered animations */
.delay-1 { animation-delay: 0.1s; }
.delay-2 { animation-delay: 0.2s; }
.delay-3 { animation-delay: 0.3s; }
.delay-4 { animation-delay: 0.4s; }
.delay-5 { animation-delay: 0.5s; }
.delay-6 { animation-delay: 0.6s; }
.delay-7 { animation-delay: 0.7s; }

/* Dark mode support */
.dark .glass-effect {
  background: rgba(0, 0, 0, 0.3);
  border-color: rgba(255, 255, 255, 0.1);
}

/* Smooth transitions for all interactive elements */
* {
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
}
</style>

# <span class="text-gradient-blue neon-text">Organizational Behavior</span>

## <span class="fadeInUp delay-2">Chapter 5: Perception and Individual Decision Making</span>

<div class="pt-12 fadeInUp delay-3">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer hover-lift glass-effect" hover="bg-white bg-opacity-10">
    Sunuma Başla <carbon:arrow-right class="inline"/>
  </span>
</div>

---
transition: fade-out
---

# <span class="text-gradient pulse">📚 Öğrenme Hedeflerimiz</span>

<v-clicks>

- 🧠 **Algıyı etkileyen faktörleri** açıklamak
- 🎯 **Atıf teorisini** tanımlamak
- 🔗 **Algı ve karar verme arasındaki bağlantıyı** anlamak
- ⚖️ **Rasyonel karar verme modelini** sınırlı rasyonellik ve sezgi ile karşılaştırmak
- 👥 **Bireysel farklılıkların ve örgütsel kısıtlamaların** karar vermeyi nasıl etkilediğini kavramak
- 🤝 **Üç etik karar kriterini** karşılaştırmak
- 💡 **Yaratıcılığın üç aşamalı modelini** tanımlamak

</v-clicks>

---
layout: two-cols
transition: slide-up
---

# <span class="text-gradient-fire">👁️ Algı Nedir?</span>

<v-clicks>

Algı, bireylerin çevrelerine anlam vermek için duyusal izlenimlerini organize ettiği ve yorumladığı bir **süreçtir**.

### Neden Önemli?

İnsanların davranışları gerçekliğin kendisine değil, **gerçekliğe ilişkin algılarına** dayanır.

</v-clicks>

::right::

<div v-click class="mt-20 ml-8">
  <div class="text-6xl mb-4">🎭</div>
  <div class="text-sm italic text-gray-400">
    "Gerçeklik değil, algılanan gerçeklik davranışı belirler."
  </div>
</div>

---
transition: slide-left
---

# 🎯 Algıyı Etkileyen Faktörler

<div class="grid grid-cols-3 gap-8 mt-8">

<div v-click class="text-center p-6 rounded-lg bg-blue-500 bg-opacity-10 hover-lift card-3d fadeInUp delay-1">
  <div class="text-4xl mb-4 float">👤</div>
  <h3 class="font-bold mb-2">Algılayan</h3>
  <ul class="text-sm text-left">
    <li>Tutumlar</li>
    <li>Kişilik</li>
    <li>Güdüler</li>
    <li>İlgi alanları</li>
    <li>Geçmiş deneyimler</li>
    <li>Beklentiler</li>
  </ul>
</div>

<div v-click class="text-center p-6 rounded-lg bg-green-500 bg-opacity-10 hover-lift card-3d fadeInUp delay-2">
  <div class="text-4xl mb-4 float">🎯</div>
  <h3 class="font-bold mb-2">Hedef</h3>
  <ul class="text-sm text-left">
    <li>Yenilik</li>
    <li>Hareket</li>
    <li>Sesler</li>
    <li>Boyut</li>
    <li>Arka plan</li>
    <li>Yakınlık</li>
  </ul>
</div>

<div v-click class="text-center p-6 rounded-lg bg-purple-500 bg-opacity-10 hover-lift card-3d fadeInUp delay-3">
  <div class="text-4xl mb-4 float">🌍</div>
  <h3 class="font-bold mb-2">Durum</h3>
  <ul class="text-sm text-left">
    <li>Zaman</li>
    <li>İş ortamı</li>
    <li>Sosyal ortam</li>
  </ul>
</div>

</div>

---
layout: center
class: text-center
transition: fade
---

# <span class="neon-text pulse">🔍 Atıf Teorisi</span>

Bir bireyin davranışını gözlemlediğimizde, bunun **içsel mi yoksa dışsal mı** kaynaklı olduğunu belirlemeye çalışırız

---
transition: slide-up
---

# 📊 Atıf Teorisinin Üç Faktörü

<div class="grid grid-cols-3 gap-6 mt-12">

<div v-click="1" class="p-6 rounded-lg bg-gradient-to-br from-pink-500 to-rose-500 bg-opacity-20 slideInLeft hover-lift shine-effect">
  <div class="text-3xl mb-3 pulse">🎨</div>
  <h3 class="font-bold text-lg mb-2">Ayırt Edicilik</h3>
  <p class="text-sm">Kişi farklı durumlarda farklı mı davranıyor?</p>
</div>

<div v-click="2" class="p-6 rounded-lg bg-gradient-to-br from-blue-500 to-cyan-500 bg-opacity-20 fadeInUp delay-2 hover-lift shine-effect">
  <div class="text-3xl mb-3 pulse">👥</div>
  <h3 class="font-bold text-lg mb-2">Uzlaşma</h3>
  <p class="text-sm">Herkes aynı durumda aynı şekilde mi tepki veriyor?</p>
</div>

<div v-click="3" class="p-6 rounded-lg bg-gradient-to-br from-green-500 to-emerald-500 bg-opacity-20 slideInRight hover-lift shine-effect">
  <div class="text-3xl mb-3 pulse">🔄</div>
  <h3 class="font-bold text-lg mb-2">Tutarlılık</h3>
  <p class="text-sm">Kişi zaman içinde tutarlı mı davranıyor?</p>
</div>

</div>

<div v-click="4" class="mt-12 p-4 bg-yellow-500 bg-opacity-10 rounded-lg">
  <p class="text-center"><strong>İçsel Nedenler:</strong> Bireyin kişisel kontrolü altında olan faktörler</p>
  <p class="text-center mt-2"><strong>Dışsal Nedenler:</strong> Dış sebeplerden kaynaklanan faktörler</p>
</div>

---
transition: slide-left
---

# ⚠️ Atıf Hataları ve Önyargılar

<v-clicks>

<div class="mb-6 p-4 rounded-lg bg-red-500 bg-opacity-10">
  <h3 class="font-bold text-xl mb-2">🚫 Temel Atıf Hatası</h3>
  <p>Dışsal faktörlerin etkisini <strong>küçümseme</strong> ve içsel faktörlerin etkisini <strong>abartma</strong> eğilimi</p>
</div>

<div class="mb-6 p-4 rounded-lg bg-blue-500 bg-opacity-10">
  <h3 class="font-bold text-xl mb-2">😎 Kendi Kendine Hizmet Eden Önyargı</h3>
  <p>Başarıları <strong>kendimize</strong>, başarısızlıkları <strong>dış faktörlere</strong> atfetme eğilimi</p>
</div>

</v-clicks>

---
transition: fade-out
---

# 🎭 Başkalarını Yargılamada Kısayollar

<div class="grid grid-cols-2 gap-6 mt-8">

<div v-click="1" class="p-5 rounded-lg bg-gradient-to-r from-purple-500 to-pink-500 bg-opacity-15">
  <h3 class="font-bold text-lg mb-2">👓 Seçici Algılama</h3>
  <p class="text-sm">Etrafımızda olan her şeyi gözlemleyemeyiz, bu yüzden seçici algılama yaparız</p>
</div>

<div v-click="2" class="p-5 rounded-lg bg-gradient-to-r from-blue-500 to-cyan-500 bg-opacity-15">
  <h3 class="font-bold text-lg mb-2">😇 Hale Etkisi</h3>
  <p class="text-sm">Tek bir özelliğe dayanarak genel bir izlenim oluşturma</p>
</div>

<div v-click="3" class="p-5 rounded-lg bg-gradient-to-r from-green-500 to-teal-500 bg-opacity-15">
  <h3 class="font-bold text-lg mb-2">⚖️ Karşıtlık Etkileri</h3>
  <p class="text-sm">Bir kişiyi izole bir şekilde değerlendirmeyiz; yakın zamanda karşılaştığımız diğer kişilerden etkileniriz</p>
</div>

<div v-click="4" class="p-5 rounded-lg bg-gradient-to-r from-orange-500 to-red-500 bg-opacity-15">
  <h3 class="font-bold text-lg mb-2">🏷️ Kalıp Yargılar</h3>
  <p class="text-sm">Bir kişiyi, ait olduğu gruba dair algımıza dayanarak yargılama</p>
</div>

</div>

---
layout: two-cols
transition: slide-up
---

# 💼 Örgütlerde Uygulamalar

<v-clicks>

### 👔 İş Görüşmeleri
- Görüşmeciler çoğunlukla yanlış algısal yargılarda bulunur
- İlk 4-5 dakikada oluşan izlenimler çabucak yerleşir

### 📈 Performans Beklentileri
- **Kendini gerçekleştiren kehanet** (Pygmalion etkisi)
- Beklentiler gerçeğe dönüşür

</v-clicks>

::right::

<div v-click class="mt-16 ml-4">
  <div class="p-6 rounded-lg bg-yellow-500 bg-opacity-15">
    <h3 class="font-bold text-lg mb-3">📊 Performans Değerlendirme</h3>
    <p class="text-sm mb-3">Çalışan performans değerlendirmesi büyük ölçüde algısal sürece bağlıdır</p>
    <ul class="text-sm space-y-1">
      <li>✓ Öznel ölçümler</li>
      <li>✓ Seçici algı</li>
      <li>✓ Karşıtlık etkileri</li>
      <li>✓ Hale etkisi</li>
    </ul>
  </div>
</div>

---
layout: center
class: text-center
transition: fade
---

# 🤔 Algı ve Karar Verme Arasındaki Bağlantı

<v-clicks>

<div class="text-6xl my-8">🧩</div>

Bireyler **karar verir** - iki veya daha fazla alternatif arasından seçim yapar

Karar verme bir **soruna tepki** olarak gerçekleşir

<div class="mt-8 p-4 bg-blue-500 bg-opacity-10 rounded-lg inline-block">
Bir kişinin sorunu, başka birisi için tatmin edici bir durum olabilir
</div>

</v-clicks>

---
transition: slide-left
---

# <span class="text-gradient">🎯 Rasyonel Karar Verme Modeli</span>

<div class="mt-8">

<v-clicks>

<div class="flex items-center mb-4 p-4 rounded-lg bg-gradient-to-r from-blue-500 to-cyan-500 bg-opacity-15 slideInLeft delay-1 hover-lift">
  <div class="text-3xl mr-4">1️⃣</div>
  <div><strong>Problemi tanımla</strong></div>
</div>

<div class="flex items-center mb-4 p-4 rounded-lg bg-gradient-to-r from-green-500 to-teal-500 bg-opacity-15 slideInLeft delay-2 hover-lift">
  <div class="text-3xl mr-4">2️⃣</div>
  <div><strong>Karar kriterlerini belirle</strong></div>
</div>

<div class="flex items-center mb-4 p-4 rounded-lg bg-gradient-to-r from-yellow-500 to-orange-500 bg-opacity-15 slideInLeft delay-3 hover-lift">
  <div class="text-3xl mr-4">3️⃣</div>
  <div><strong>Kriterlere ağırlık ver</strong></div>
</div>

<div class="flex items-center mb-4 p-4 rounded-lg bg-gradient-to-r from-pink-500 to-rose-500 bg-opacity-15 slideInLeft delay-4 hover-lift">
  <div class="text-3xl mr-4">4️⃣</div>
  <div><strong>Alternatifleri geliştir</strong></div>
</div>

<div class="flex items-center mb-4 p-4 rounded-lg bg-gradient-to-r from-purple-500 to-indigo-500 bg-opacity-15 slideInLeft delay-5 hover-lift">
  <div class="text-3xl mr-4">5️⃣</div>
  <div><strong>Alternatifleri değerlendir</strong></div>
</div>

<div class="flex items-center mb-4 p-4 rounded-lg bg-gradient-to-r from-red-500 to-pink-500 bg-opacity-15 slideInLeft delay-6 hover-lift">
  <div class="text-3xl mr-4">6️⃣</div>
  <div><strong>En iyi alternatifi seç</strong></div>
</div>

</v-clicks>

</div>

---
transition: fade
---

# 📋 Rasyonel Model Varsayımları

<v-clicks>

<div class="mt-8 space-y-6">

<div class="p-6 rounded-lg bg-blue-500 bg-opacity-10">
  <h3 class="font-bold mb-2">✅ Karar verici...</h3>
  <ul class="space-y-2">
    <li>📚 <strong>Eksiksiz bilgiye</strong> sahiptir</li>
    <li>🎯 Tüm ilgili seçenekleri <strong>tarafsız bir şekilde</strong> belirleyebilir</li>
    <li>💎 <strong>En yüksek faydaya</strong> sahip seçeneği seçer</li>
  </ul>
</div>

<div class="p-6 rounded-lg bg-red-500 bg-opacity-10">
  <h3 class="font-bold mb-2">⚠️ Gerçekte...</h3>
  <p>Gerçek dünyadaki kararların çoğu rasyonel modeli takip <strong>ETMEZ</strong></p>
</div>

</div>

</v-clicks>

---
layout: two-cols
transition: slide-up
---

# 🔄 Sınırlı Rasyonellik

<v-clicks>

İnsanlar karmaşık bir problemi **kolayca anlaşılabilir bir düzeye** indirerek yanıt verir

### Tatmin Ederler
Yeterli ve tatmin edici çözümler ararlar

### Basitleştirilmiş Modeller
Temel özellikleri çıkaran modeller oluştururlar

</v-clicks>

::right::

<div v-click class="mt-12 ml-4">
  <div class="p-6 rounded-lg bg-gradient-to-br from-yellow-500 to-orange-500 bg-opacity-20">
    <h3 class="font-bold text-lg mb-3">🎯 Nasıl Çalışır?</h3>
    <ol class="text-sm space-y-3">
      <li><strong>1.</strong> Problem belirlenir</li>
      <li><strong>2.</strong> Kriter ve seçenekler aranır</li>
      <li><strong>3.</strong> Sınırlı liste belirlenir</li>
      <li><strong>4.</strong> "Yeterince iyi" çözüm bulunur</li>
    </ol>
  </div>
</div>

---
transition: slide-left
---

# 💭 Sezgisel Karar Verme

<v-clicks>

<div class="mt-8 p-6 rounded-lg bg-gradient-to-r from-purple-500 to-pink-500 bg-opacity-15">
  <h3 class="text-2xl font-bold mb-4">Sezgi Nedir?</h3>
  <ul class="space-y-3">
    <li>🧠 Bilinçli düşüncenin <strong>dışında</strong> gerçekleşir</li>
    <li>🔗 Bütünsel ilişkilere ve bağlantılara dayanır</li>
    <li>⚡ <strong>Hızlıdır</strong></li>
    <li>❤️ Duygusal olarak <strong>yüklüdür</strong></li>
  </ul>
</div>

<div class="mt-6 p-6 rounded-lg bg-green-500 bg-opacity-10">
  <h3 class="font-bold text-lg mb-2">🎯 Anahtar Nokta</h3>
  <p>Sezgiyi terk etmeyin veya yalnızca ona güvenmeyin; <strong>kanıtlar ve iyi yargı ile destekleyin</strong></p>
</div>

</v-clicks>

---
transition: fade-out
---

# 🛡️ Önyargıları ve Hataları Azaltma

<div class="grid grid-cols-2 gap-6 mt-6">

<div v-click="1" class="p-5 rounded-lg bg-blue-500 bg-opacity-10">
  <h3 class="font-bold mb-2">🎯 Hedeflere Odaklan</h3>
  <p class="text-sm">Hedefler olmadan rasyonel olamazsınız. Net hedefler, karar vermeyi kolaylaştırır</p>
</div>

<div v-click="2" class="p-5 rounded-lg bg-red-500 bg-opacity-10">
  <h3 class="font-bold mb-2">🔍 İnançlarınızı Yalanlayan Bilgileri Arayın</h3>
  <p class="text-sm">İnançlarınızla çelişen bilgileri aktif olarak arayın</p>
</div>

<div v-click="3" class="p-5 rounded-lg bg-yellow-500 bg-opacity-10">
  <h3 class="font-bold mb-2">🎲 Rastgele Olaylardan Anlam Yaratmayın</h3>
  <p class="text-sm">Kontrol dışımızda olan olayları kabul edin</p>
</div>

<div v-click="4" class="p-5 rounded-lg bg-green-500 bg-opacity-10">
  <h3 class="font-bold mb-2">➕ Seçeneklerinizi Artırın</h3>
  <p class="text-sm">Daha fazla çeşitli alternatif üretin</p>
</div>

</div>

---
transition: slide-up
---

# ⚠️ Yaygın Önyargılar ve Hatalar (1/2)

<div class="space-y-4 mt-6">

<div v-click="1" class="p-5 rounded-lg bg-gradient-to-r from-red-500 to-pink-500 bg-opacity-15">
  <h3 class="font-bold text-lg mb-2">😎 Aşırı Güven Önyargısı</h3>
  <p class="text-sm">Performans ve yetenekleri aşırı tahmin etme eğilimi</p>
</div>

<div v-click="2" class="p-5 rounded-lg bg-gradient-to-r from-blue-500 to-cyan-500 bg-opacity-15">
  <h3 class="font-bold text-lg mb-2">⚓ Sabitleme Önyargısı</h3>
  <p class="text-sm">İlk bilgiye takılı kalma ve yeterince ayarlama yapamama</p>
</div>

<div v-click="3" class="p-5 rounded-lg bg-gradient-to-r from-green-500 to-teal-500 bg-opacity-15">
  <h3 class="font-bold text-lg mb-2">✅ Doğrulama Önyargısı</h3>
  <p class="text-sm">Geçmiş seçimleri onaylayan bilgileri arama</p>
</div>

<div v-click="4" class="p-5 rounded-lg bg-gradient-to-r from-purple-500 to-indigo-500 bg-opacity-15">
  <h3 class="font-bold text-lg mb-2">📊 Kullanılabilirlik Önyargısı</h3>
  <p class="text-sm">Kolayca erişilebilir bilgilere dayanarak yargılama</p>
</div>

</div>

---
transition: slide-left
---

# ⚠️ Yaygın Önyargılar ve Hatalar (2/2)

<div class="space-y-4 mt-6">

<div v-click="1" class="p-5 rounded-lg bg-gradient-to-r from-orange-500 to-red-500 bg-opacity-15">
  <h3 class="font-bold text-lg mb-2">📈 Taahhüdün Artması</h3>
  <p class="text-sm">Yanlış olduğuna dair net kanıtlar olsa bile bir kararla devam etme</p>
</div>

<div v-click="2" class="p-5 rounded-lg bg-gradient-to-r from-yellow-500 to-orange-500 bg-opacity-15">
  <h3 class="font-bold text-lg mb-2">🎲 Rastgelelik Hatası</h3>
  <p class="text-sm">Rastgele olayların sonucunu tahmin edebileceğimize inanma</p>
</div>

<div v-click="3" class="p-5 rounded-lg bg-gradient-to-r from-pink-500 to-rose-500 bg-opacity-15">
  <h3 class="font-bold text-lg mb-2">🛡️ Risk Kaçınma</h3>
  <p class="text-sm">Riskli bir sonuç yerine kesin bir şeyi tercih etme</p>
</div>

<div v-click="4" class="p-5 rounded-lg bg-gradient-to-r from-blue-500 to-purple-500 bg-opacity-15">
  <h3 class="font-bold text-lg mb-2">🔮 Geriye Dönük Önyargı</h3>
  <p class="text-sm">Olayı önceden tahmin ettiğimize yanlış bir şekilde inanma</p>
</div>

</div>

---
layout: two-cols
transition: fade
---

# 👤 Bireysel Farklılıklar

<v-clicks>

### 🧩 Kişilik
- Sorumluluk
- Yüksek özgüven

### ⚧️ Cinsiyet
- Düşüncelerde takılma

### 🧠 Zihinsel Yetenek

### 🌍 Kültürel Farklılıklar

</v-clicks>

::right::

<div v-click class="mt-8 ml-4">
  <h2 class="text-2xl font-bold mb-6">🏢 Örgütsel Kısıtlamalar</h2>
  <div class="space-y-4">
    <div class="p-4 rounded-lg bg-blue-500 bg-opacity-10">
      <p>📊 Performans Değerlendirme Sistemleri</p>
    </div>
    <div class="p-4 rounded-lg bg-green-500 bg-opacity-10">
      <p>🎁 Ödül Sistemleri</p>
    </div>
    <div class="p-4 rounded-lg bg-yellow-500 bg-opacity-10">
      <p>📋 Resmi Düzenlemeler</p>
    </div>
    <div class="p-4 rounded-lg bg-red-500 bg-opacity-10">
      <p>⏱️ Zaman Kısıtlamaları</p>
    </div>
    <div class="p-4 rounded-lg bg-purple-500 bg-opacity-10">
      <p>📚 Tarihsel Emsal</p>
    </div>
  </div>
</div>

---
transition: slide-up
---

# 🤝 Etik Karar Kriterleri

<div class="grid grid-cols-3 gap-6 mt-8">

<div v-click="1" class="p-6 rounded-lg bg-gradient-to-br from-blue-500 to-cyan-500 bg-opacity-20 card-3d interactive-card border-animated">
  <div class="text-4xl mb-4 float">⚖️</div>
  <h3 class="font-bold text-lg mb-3">Faydacılık</h3>
  <p class="text-sm">Kararlar yalnızca <strong>sonuçlarına</strong> göre alınır</p>
</div>

<div v-click="2" class="p-6 rounded-lg bg-gradient-to-br from-green-500 to-teal-500 bg-opacity-20 card-3d interactive-card border-animated">
  <div class="text-4xl mb-4 float">🛡️</div>
  <h3 class="font-bold text-lg mb-3">Haklara Odaklanma</h3>
  <p class="text-sm">Temel özgürlüklerle tutarlı kararlar</p>
</div>

<div v-click="3" class="p-6 rounded-lg bg-gradient-to-br from-purple-500 to-pink-500 bg-opacity-20 card-3d interactive-card border-animated">
  <div class="text-4xl mb-4 float">⚖️</div>
  <h3 class="font-bold text-lg mb-3">Adalet</h3>
  <p class="text-sm">Kuralları <strong>adil ve tarafsız</strong> uygulama</p>
</div>

</div>

<div v-click="4" class="mt-8 p-6 rounded-lg bg-yellow-500 bg-opacity-10">
  <h3 class="font-bold text-lg mb-2">📚 Davranışsal Etik</h3>
  <p class="text-sm">İnsanların etik ikilemlerle karşılaştığında nasıl davrandığını analiz eder</p>
</div>

---
transition: slide-left
---

# 🤥 Yalan ve Etik

<div class="mt-8 space-y-6">

<div v-click="1" class="p-6 rounded-lg bg-red-500 bg-opacity-15">
  <h3 class="text-2xl font-bold mb-4">Yalanın Etkisi</h3>
  <ul class="space-y-3">
    <li>🚫 En yaygın etik dışı aktivitelerden biridir</li>
    <li>⚠️ Sağlam karar verme çabalarını baltalar</li>
    <li>📊 Gerçekler yanlış sunulduğunda iyi kararlar alınamaz</li>
  </ul>
</div>

<div v-click="2" class="p-6 rounded-lg bg-orange-500 bg-opacity-15">
  <h3 class="font-bold text-lg mb-2">🏢 Yöneticiler ve Örgütler İçin</h3>
  <p>Gerçekler yanlış temsil edildiğinde ve insanlar davranışları için yanlış güdüler verdiğinde iyi kararlar verilemez</p>
</div>

</div>

---
layout: center
class: text-center
transition: fade
---

# <span class="text-gradient-fire neon-text">💡 Yaratıcılık</span>

<v-clicks>

<div class="text-6xl my-8 pulse float">✨</div>

**Yaratıcılık**, yeni ve yararlı fikirler üretme yeteneğidir

Bu fikirler daha önce yapılanlardan farklı ancak probleme uygun olmalıdır

</v-clicks>

---
transition: slide-up
---

# 🎨 Yaratıcılığın Üç Aşamalı Modeli

<div class="mt-8">

<v-clicks>

<div class="p-6 mb-6 rounded-lg bg-gradient-to-r from-blue-500 to-cyan-500 bg-opacity-15">
  <h3 class="font-bold text-xl mb-3">1️⃣ Neden ve Potansiyel Aşaması</h3>
  <p class="text-sm">Yaratıcılığın tetiklenmesi ve ortaya çıkma olasılığı</p>
</div>

<div class="p-6 mb-6 rounded-lg bg-gradient-to-r from-green-500 to-teal-500 bg-opacity-15">
  <h3 class="font-bold text-xl mb-3">2️⃣ Yaratıcı Davranış Aşaması</h3>
  <p class="text-sm">Fikirler üretilir, deneyler yapılır ve yenilikçi çözümler geliştirilir</p>
</div>

<div class="p-6 mb-6 rounded-lg bg-gradient-to-r from-purple-500 to-pink-500 bg-opacity-15">
  <h3 class="font-bold text-xl mb-3">3️⃣ Yaratıcı Sonuçlar Aşaması</h3>
  <p class="text-sm">Yeni ve yararlı fikirler ortaya çıkar ve uygulanır</p>
</div>

</v-clicks>

</div>

---
transition: slide-left
---

# 🎯 Yöneticiler İçin Çıkarımlar (1/3)

<v-clicks>

<div class="mt-8 p-6 rounded-lg bg-gradient-to-br from-blue-500 to-cyan-500 bg-opacity-20">
  <h3 class="text-xl font-bold mb-4">🎭 Algı ve Davranış</h3>
  <p>Davranış algıyı takip eder. İşteki davranışları etkilemek için insanların işlerini nasıl algıladıklarını değerlendirin. Kafa karıştırıcı davranışlar genellikle başlangıçtaki algıları anlayarak açıklanabilir.</p>
</div>

</v-clicks>

---
transition: fade
---

# 🎯 Yöneticiler İçin Çıkarımlar (2/3)

<v-clicks>

<div class="mt-8 p-6 rounded-lg bg-gradient-to-br from-green-500 to-teal-500 bg-opacity-20">
  <h3 class="text-xl font-bold mb-4">🧠 Önyargıları Tanıma</h3>
  <p>Algısal önyargıları ve karar verme hatalarını tanıyarak daha iyi kararlar verin. Bu problemler hakkında bilgi sahibi olmak her zaman hata yapmamızı engellemez, ancak yardımcı olur.</p>
</div>

<div class="mt-6 p-6 rounded-lg bg-gradient-to-br from-yellow-500 to-orange-500 bg-opacity-20">
  <h3 class="text-xl font-bold mb-4">🌍 Kültürel Uyum</h3>
  <p>Karar verme yaklaşımınızı faaliyet gösterdiğiniz ulusal kültüre ve kuruluşunuzun değer verdiği kriterlere göre ayarlayın.</p>
</div>

</v-clicks>

---
transition: slide-up
---

# 🎯 Yöneticiler İçin Çıkarımlar (3/3)

<v-clicks>

<div class="mt-8 p-6 rounded-lg bg-gradient-to-br from-purple-500 to-pink-500 bg-opacity-20">
  <h3 class="text-xl font-bold mb-4">⚖️ Rasyonel Analiz + Sezgi</h3>
  <p>Rasyonel analizi sezgi ile birleştirin. Bunlar çelişen yaklaşımlar değildir. Her ikisini de kullanarak karar verme etkinliğinizi artırabilirsiniz.</p>
</div>

<div class="mt-6 p-6 rounded-lg bg-gradient-to-br from-red-500 to-rose-500 bg-opacity-20">
  <h3 class="text-xl font-bold mb-4">💡 Yaratıcılığı Geliştirin</h3>
  <p>Yaratıcılığınızı artırmaya çalışın. Problemlere yeni çözümler aktif olarak arayın, problemleri yeni şekillerde görmeye çalışın, analojiler kullanın ve yaratıcı yetenekleri işe alın.</p>
</div>

</v-clicks>

---
layout: center
class: text-center
transition: fade-out
---

# 🎓 Özet

<div class="grid grid-cols-2 gap-8 mt-12">

<div v-click="1" class="p-6 rounded-lg bg-blue-500 bg-opacity-10 glass-effect hover-lift fadeInUp delay-1">
  <div class="text-4xl mb-3 pulse">👁️</div>
  <h3 class="font-bold mb-2">Algı</h3>
  <p class="text-sm">Davranışı şekillendiren sübjektif gerçeklik</p>
</div>

<div v-click="2" class="p-6 rounded-lg bg-green-500 bg-opacity-10 glass-effect hover-lift fadeInUp delay-2">
  <div class="text-4xl mb-3 pulse">🎯</div>
  <h3 class="font-bold mb-2">Atıf</h3>
  <p class="text-sm">Davranışların nedenlerini anlama</p>
</div>

<div v-click="3" class="p-6 rounded-lg bg-purple-500 bg-opacity-10 glass-effect hover-lift fadeInUp delay-3">
  <div class="text-4xl mb-3 pulse">🤔</div>
  <h3 class="font-bold mb-2">Karar Verme</h3>
  <p class="text-sm">Rasyonellik, sınırlar ve önyargılar</p>
</div>

<div v-click="4" class="p-6 rounded-lg bg-orange-500 bg-opacity-10 glass-effect hover-lift fadeInUp delay-4">
  <div class="text-4xl mb-3 pulse">💡</div>
  <h3 class="font-bold mb-2">Yaratıcılık</h3>
  <p class="text-sm">Yeni ve yararlı fikirler üretme</p>
</div>

</div>

---
layout: end
class: text-center
---

# Teşekkürler! 🙏

## Sorularınız için hazırım

<div class="mt-8 text-sm text-gray-400">
Organizational Behavior - Chapter 5<br>
Perception and Individual Decision Making
</div>