[blind_moment.html](https://github.com/user-attachments/files/35842123/blind_moment.html)
# blind-moment<!DOCTYPE html>
<html lang="ko" class="dark scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BLIND MOMENT — 심야 대리운전 &amp; 프라이빗 에스코트</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+KR:wght@300;400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Noto Sans KR', 'Inter', 'sans-serif'],
          },
          colors: {
            voidblack: '#07070a',
            charcoal: '#101016',
            panel: '#15151e',
            accentPurple: '#a855f7',
          },
        },
      },
    };
  </script>
  <style>
    /* 커스텀 스크롤바 및 은은한 보라빛 배경 그라데이션 */
    ::-webkit-scrollbar {
      width: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #07070a;
    }
    ::-webkit-scrollbar-thumb {
      background: #272338;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #a855f7;
    }

    .hero-ambient {
      background:
        radial-gradient(ellipse 75% 45% at 50% 12%, rgba(168, 85, 247, 0.16), transparent 70%),
        radial-gradient(circle at 80% 75%, rgba(168, 85, 247, 0.06), transparent 55%);
    }

    .surface-card {
      background: rgba(21, 21, 30, 0.72);
      border: 1px solid rgba(168, 85, 247, 0.14);
      backdrop-filter: blur(10px);
    }

    .surface-card:hover {
      border-color: rgba(168, 85, 247, 0.36);
    }

    /* 스크롤 등장 애니메이션 */
    .reveal-on-scroll {
      opacity: 0;
      transform: translateY(20px);
      transition: opacity 0.7s cubic-bezier(0.22, 1, 0.36, 1), transform 0.7s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .reveal-on-scroll.is-visible {
      opacity: 1;
      transform: translateY(0);
    }

    @keyframes slowPulseLine {
      0%, 100% { opacity: 0.35; transform: scaleY(0.85); }
      50% { opacity: 0.95; transform: scaleY(1.05); }
    }
    .scroll-cue-line {
      animation: slowPulseLine 2.4s ease-in-out infinite;
    }
  </style>
</head>
<body class="bg-voidblack text-zinc-100 antialiased selection:bg-purple-500/25 selection:text-purple-200 overflow-x-hidden">
  <!-- 배경 조명 레이어 -->
  <div class="hero-ambient fixed inset-0 pointer-events-none z-0"></div>

  <div class="relative z-10">
    <!-- 1. 첫 화면 (히어로): 브랜드명, 한 줄 카피, 스크롤 유도 안내 -->
    <section id="top" class="min-h-screen flex flex-col justify-between items-center text-center px-5 sm:px-8 py-10 max-w-4xl mx-auto">
      <div class="w-full flex items-center justify-between text-xs tracking-[0.2em] uppercase text-zinc-500">
        <span>PRIVATE CHAUFFEUR &amp; ESCORT</span>
        <span class="inline-flex items-center gap-1.5 text-purple-400/90">
          <span class="w-1.5 h-1.5 rounded-full bg-purple-500"></span>
          NIGHT SERVICE
        </span>
      </div>

      <div class="my-auto py-12 space-y-6">
        <p class="text-xs sm:text-sm tracking-[0.28em] uppercase text-purple-400 font-medium">
          LATE-NIGHT AGENCY
        </p>
        <h1 class="text-4xl sm:text-6xl md:text-7xl font-bold tracking-tight text-white">
          BLIND MOMENT
        </h1>
        <p class="max-w-xl mx-auto text-base sm:text-lg md:text-xl text-zinc-300 font-normal leading-relaxed">
          기록되지 않는 밤, 당신에게.
        </p>
      </div>

      <!-- 스크롤 유도 안내 -->
      <a href="#about" class="group flex flex-col items-center gap-2.5 text-xs tracking-widest text-zinc-400 hover:text-purple-300 transition">
        <span>SCROLL TO EXPLORE</span>
        <span class="w-[1px] h-10 bg-gradient-to-b from-purple-400 to-transparent scroll-cue-line"></span>
      </a>
    </section>

    <!-- 메인 소개 섹션 컨테이너 -->
    <main class="max-w-4xl mx-auto px-5 sm:px-8 space-y-24 sm:space-y-32 pb-20">
      <!-- 2. BLIND MOMENT는 어떤 곳인가 -->
      <section id="about" class="reveal-on-scroll pt-6">
        <div class="space-y-4 mb-8">
          <span class="text-xs font-semibold tracking-[0.22em] uppercase text-purple-400">
            01 · WHO WE ARE
          </span>
          <h2 class="text-2xl sm:text-4xl font-bold tracking-tight text-white leading-snug">
            프라이빗 대리운전·심야 의전 에이전시
          </h2>
          <p class="text-sm sm:text-base text-zinc-400 leading-relaxed max-w-2xl">
            화려한 일정이 끝난 뒤, 혹은 누구에게도 들키고 싶지 않은 심야 시간대에 BLIND MOMENT는 단순한 이동 수단을 넘어 안전한 사적 공간의 연장을 제공합니다.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 sm:gap-5">
          <div class="surface-card rounded-2xl p-6 transition duration-300">
            <span class="text-xs font-semibold text-purple-400 tracking-wider">NIGHT MOBILITY</span>
            <h3 class="text-lg font-semibold text-white mt-2 mb-2.5">심야 이동</h3>
            <p class="text-sm text-zinc-400 leading-relaxed">
              자정 이후의 낯선 도로와 늦은 귀갓길에서도 흔들림 없는 주행 감각으로 출발지부터 목적지까지 매끄럽게 이어 드립니다.
            </p>
          </div>

          <div class="surface-card rounded-2xl p-6 transition duration-300">
            <span class="text-xs font-semibold text-purple-400 tracking-wider">PRIVACY FIRST</span>
            <h3 class="text-lg font-semibold text-white mt-2 mb-2.5">비밀 유지</h3>
            <p class="text-sm text-zinc-400 leading-relaxed">
              탑승자의 동선과 상황, 차 안에서 오간 어떤 흔적도 외부로 새어나가지 않도록 철저한 보안과 절제를 기본으로 합니다.
            </p>
          </div>

          <div class="surface-card rounded-2xl p-6 transition duration-300">
            <span class="text-xs font-semibold text-purple-400 tracking-wider">BESPOKE ESCORT</span>
            <h3 class="text-lg font-semibold text-white mt-2 mb-2.5">VIP·프라이빗 에스코트</h3>
            <p class="text-sm text-zinc-400 leading-relaxed">
              공식적인 시선이 부담스러운 이들과 가족, 개인적인 시간이 필요한 순간을 위해 맞춤형 프라이빗 에스코트를 제공합니다.
            </p>
          </div>
        </div>
      </section>

      <!-- 3. 핵심 서비스 -->
      <section id="services" class="reveal-on-scroll">
        <div class="space-y-4 mb-8">
          <span class="text-xs font-semibold tracking-[0.22em] uppercase text-purple-400">
            02 · CORE SERVICES
          </span>
          <h2 class="text-2xl sm:text-4xl font-bold tracking-tight text-white leading-snug">
            상황과 호흡에 맞춘 세 가지 핵심 서비스
          </h2>
          <p class="text-sm sm:text-base text-zinc-400 leading-relaxed max-w-2xl">
            정형화된 매뉴얼 대신 그날 밤의 컨디션과 동선, 함께하는 이의 상태까지 세심하게 고려해 차분히 지원합니다.
          </p>
        </div>

        <div class="space-y-4">
          <article class="surface-card rounded-2xl p-6 sm:p-7 flex flex-col sm:flex-row sm:items-start justify-between gap-4 transition duration-300">
            <div class="space-y-2 max-w-2xl">
              <div class="flex items-center gap-3">
                <span class="text-xs font-mono px-2.5 py-1 rounded-full bg-purple-500/15 text-purple-300 border border-purple-400/25">
                  SERVICE 01
                </span>
                <h3 class="text-lg sm:text-xl font-semibold text-white">심야 대리운전·프라이빗 이동</h3>
              </div>
              <p class="text-sm text-zinc-400 leading-relaxed">
                고객 소유의 차량으로 직접 운전하거나 전용 프라이빗 라인을 통해 심야 시간대 안전하고 정숙한 이동을 책임집니다.
              </p>
            </div>
          </article>

          <article class="surface-card rounded-2xl p-6 sm:p-7 flex flex-col sm:flex-row sm:items-start justify-between gap-4 transition duration-300">
            <div class="space-y-2 max-w-2xl">
              <div class="flex items-center gap-3">
                <span class="text-xs font-mono px-2.5 py-1 rounded-full bg-purple-500/15 text-purple-300 border border-purple-400/25">
                  SERVICE 02
                </span>
                <h3 class="text-lg sm:text-xl font-semibold text-white">동행·케어 서포트</h3>
              </div>
              <p class="text-sm text-zinc-400 leading-relaxed">
                갑작스러운 컨디션 난조나 동반 가족이 함께하는 이동, 조심스러운 하차 동선 등 현장에서 필요한 세심한 케어를 지원합니다.
              </p>
            </div>
          </article>

          <article class="surface-card rounded-2xl p-6 sm:p-7 flex flex-col sm:flex-row sm:items-start justify-between gap-4 transition duration-300">
            <div class="space-y-2 max-w-2xl">
              <div class="flex items-center gap-3">
                <span class="text-xs font-mono px-2.5 py-1 rounded-full bg-purple-500/15 text-purple-300 border border-purple-400/25">
                  SERVICE 03
                </span>
                <h3 class="text-lg sm:text-xl font-semibold text-white">비공개 일정 조율</h3>
              </div>
              <p class="text-sm text-zinc-400 leading-relaxed">
                고정된 귀갓길 외에 잠깐 숨을 고르거나 경유지를 거치는 등, 노출을 피해야 하는 심야 동선을 유연하고 은밀하게 조율합니다.
              </p>
            </div>
          </article>
        </div>
      </section>

      <!-- 4. 운영 원칙 -->
      <section id="principles" class="reveal-on-scroll">
        <div class="space-y-4 mb-8">
          <span class="text-xs font-semibold tracking-[0.22em] uppercase text-purple-400">
            03 · OPERATING PRINCIPLES
          </span>
          <h2 class="text-2xl sm:text-4xl font-bold tracking-tight text-white leading-snug">
            BLIND MOMENT가 지키는 세 가지 원칙
          </h2>
          <p class="text-sm sm:text-base text-zinc-400 leading-relaxed max-w-2xl">
            신뢰는 거창한 약속이 아니라 매 순간 지켜지는 태도에서 완성됩니다.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
          <div class="border-t-2 border-purple-500/70 bg-panel/60 rounded-b-2xl p-6">
            <p class="text-xs font-semibold text-purple-400 mb-1.5">PRINCIPLE 01</p>
            <h3 class="text-lg font-semibold text-white mb-2">비밀 엄수</h3>
            <p class="text-sm text-zinc-400 leading-relaxed">
              차 안에서 보고 들은 모든 인물과 비밀은 시동이 꺼지는 순간 완벽히 잊을 것.
            </p>
          </div>

          <div class="border-t-2 border-purple-500/70 bg-panel/60 rounded-b-2xl p-6">
            <p class="text-xs font-semibold text-purple-400 mb-1.5">PRINCIPLE 02</p>
            <h3 class="text-lg font-semibold text-white mb-2">무개입 원칙</h3>
            <p class="text-sm text-zinc-400 leading-relaxed">
             고객이 눈물을 보이거나 속내를 드러내도 먼저 묻거나 참견하지 않을 것.
            </p>
          </div>

          <div class="border-t-2 border-purple-500/70 bg-panel/60 rounded-b-2xl p-6">
            <p class="text-xs font-semibold text-purple-400 mb-1.5">PRINCIPLE 03</p>
            <h3 class="text-lg font-semibold text-white mb-2">흔적 차단</h3>
            <p class="text-sm text-zinc-400 leading-relaxed">
              블랙박스와 기록 장치를 모두 끄고 어떠한 흔적도 남기지 않을 것.
            </p>
          </div>
        </div>
      </section>
    </main>

    <!-- 5. 마지막 마무리 푸터/엔딩 섹션 -->
    <footer class="reveal-on-scroll border-t border-zinc-800/80 bg-charcoal/70">
      <div class="max-w-4xl mx-auto px-5 sm:px-8 py-14 sm:py-16 flex flex-col sm:flex-row items-start sm:items-end justify-between gap-8">
        <div class="space-y-2.5">
          <p class="text-xs tracking-[0.24em] uppercase text-purple-400 font-medium">
            BLIND MOMENT
          </p>
          <p class="text-xl sm:text-2xl font-semibold text-white">
            어둠 속에서도 가장 선명한 안심을 건넵니다.
          </p>
          <p class="text-xs sm:text-sm text-zinc-400">
            심야 대리운전 · 프라이빗 에스코트 에이전시 · 비밀 엄수 운영
          </p>
        </div>

        <div class="flex flex-col sm:items-end gap-2 text-xs text-zinc-500">
          <a href="#top" class="text-zinc-300 hover:text-purple-400 transition">
            맨 위로 이동 ↑
          </a>
          <span>© BLIND MOMENT. All rights reserved.</span>
        </div>
      </div>
    </footer>
  </div>

  <script>
    // IntersectionObserver를 활용한 부드러운 스크롤 페이드인 연출
    document.addEventListener('DOMContentLoaded', () => {
      const targets = document.querySelectorAll('.reveal-on-scroll');

      if ('IntersectionObserver' in window) {
        const observer = new IntersectionObserver(
          (entries) => {
            entries.forEach((entry) => {
              if (entry.isIntersecting) {
                entry.target.classList.add('is-visible');
                observer.unobserve(entry.target);
              }
            });
          },
          {
            threshold: 0.12,
            rootMargin: '0px 0px -40px 0px',
          }
        );

        targets.forEach((el) => observer.observe(el));
      } else {
        targets.forEach((el) => el.classList.add('is-visible'));
      }
    });
  </script>
</body>
</html>
