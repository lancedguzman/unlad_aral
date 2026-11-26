<template>
  <div class="min-h-screen flex flex-col bg-slate-50 text-slate-800 overflow-x-hidden pb-20 md:pb-0">
    <!-- Top Navigation Bar -->
    <header class="sticky top-0 z-30 bg-white/95 backdrop-blur border-b border-slate-200">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 h-14 sm:h-16 flex items-center justify-between gap-3">
        <!-- Brand -->
        <button
          @click="goHome"
          class="flex items-center gap-2.5 sm:gap-3 text-left group focus:outline-none min-w-0"
        >
          <div
            class="w-9 h-9 sm:w-10 sm:h-10 rounded-xl bg-indigo-700 flex items-center justify-center text-white font-extrabold text-base sm:text-lg shadow-sm shrink-0 group-hover:scale-105 transition"
          >
            UA
          </div>
          <div class="min-w-0">
            <div class="flex items-center gap-2">
              <span class="font-extrabold text-slate-900 tracking-tight text-base sm:text-lg truncate">
                Unlad Aral
              </span>
              <span
                class="hidden sm:inline-block text-[11px] font-bold uppercase tracking-wider px-2 py-0.5 rounded-full bg-amber-100 text-amber-800 shrink-0"
              >
                Grade 7 Jumpstart Kit
              </span>
            </div>
            <p class="text-xs text-slate-500 hidden lg:block">
              Interactive Grades 4–6 Bridge Reviewer
            </p>
          </div>
        </button>

        <!-- Tablet & Laptop Nav + Mobile XP/About -->
        <div class="flex items-center gap-2 sm:gap-3 shrink-0">
          <!-- Desktop/Tablet Links -->
          <nav class="hidden md:flex items-center gap-1.5">
            <button
              @click="activeView = 'dashboard'"
              :class="[
                'px-3 py-1.5 rounded-lg text-sm font-semibold transition',
                activeView === 'dashboard'
                  ? 'bg-indigo-600 text-white shadow-sm'
                  : 'text-slate-600 hover:bg-slate-100'
              ]"
            >
              Home
            </button>
            <button
              @click="openSubject(currentSubjectId, activeMode)"
              :class="[
                'px-3 py-1.5 rounded-lg text-sm font-semibold transition',
                activeView === 'subject'
                  ? 'bg-indigo-600 text-white shadow-sm'
                  : 'text-slate-600 hover:bg-slate-100'
              ]"
            >
              Subjects
            </button>
            <button
              @click="activeView = 'transition'"
              :class="[
                'px-3 py-1.5 rounded-lg text-sm font-semibold transition',
                activeView === 'transition'
                  ? 'bg-indigo-600 text-white shadow-sm'
                  : 'text-slate-600 hover:bg-slate-100'
              ]"
            >
              G7 Jumpstart Plan
            </button>
          </nav>

          <button
            @click="showAboutModal = true"
            class="px-2.5 sm:px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold text-slate-600 hover:bg-slate-100 transition"
          >
            About CEP
          </button>

          <!-- XP Pill -->
          <div
            class="flex items-center gap-1.5 pl-2 sm:pl-3 border-l border-slate-200"
            title="Experience Points earned from study checks, flashcards, and quizzes"
          >
            <span
              class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full bg-amber-50 border border-amber-200 text-amber-800 text-xs font-bold whitespace-nowrap"
            >
              ⚡ {{ state.xp }} XP
            </span>
          </div>
        </div>
      </div>
    </header>

    <!-- Main Content Area -->
    <main class="flex-1 max-w-6xl w-full mx-auto px-4 sm:px-6 py-5 sm:py-8">
      <!-- ==================== DASHBOARD VIEW ==================== -->
      <div v-if="activeView === 'dashboard'" class="space-y-6 sm:space-y-8">
        <!-- Solid Color Hero & Mastery Banner -->
        <section
          class="rounded-2xl bg-indigo-950 text-white p-5 sm:p-7 lg:p-8 shadow-lg"
        >
          <div class="grid grid-cols-1 md:grid-cols-12 gap-5 sm:gap-6 items-center">
            <div class="md:col-span-7 lg:col-span-8 space-y-3">
              <div
                class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-indigo-900 border border-indigo-800 text-amber-300 text-[11px] sm:text-xs font-semibold"
              >
                <!-- Inline Philippine Flag SVG -->
                <svg class="w-4 h-3 rounded-[2px] shrink-0" viewBox="0 0 36 24" aria-hidden="true">
                  <rect width="36" height="12" fill="#0038A8" />
                  <rect y="12" width="36" height="12" fill="#CE1126" />
                  <polygon points="0,0 18,12 0,24" fill="#FFFFFF" />
                  <circle cx="6.2" cy="12" r="2.3" fill="#FCD116" />
                  <circle cx="2.2" cy="4.2" r="1" fill="#FCD116" />
                  <circle cx="2.2" cy="19.8" r="1" fill="#FCD116" />
                  <circle cx="13.5" cy="12" r="1" fill="#FCD116" />
                </svg>
                <span>DepEd &amp; EDCOM 2 Aligned Bridge Program</span>
              </div>
              <h1 class="text-2xl sm:text-3xl lg:text-4xl font-extrabold tracking-tight leading-tight">
                Step into Grade 7 Ready &amp; Confident.
              </h1>
              <p class="text-indigo-100 text-sm sm:text-base max-w-2xl leading-relaxed">
                Master essential Grades 4–6 competencies in <strong>English</strong>,
                <strong>Mathematics</strong>, <strong>Science</strong>, and <strong>Filipino</strong>
                through interactive study guides, 3D flip flashcards, and instant-feedback quizzes.
              </p>
              <div class="pt-2 flex flex-col sm:flex-row flex-wrap items-stretch sm:items-center gap-2.5 sm:gap-3">
                <button
                  @click="startMixedChallenge"
                  class="w-full sm:w-auto px-5 py-3 sm:py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 active:scale-[0.99] text-slate-950 font-bold text-sm shadow transition flex items-center justify-center gap-2"
                >
                  <span>🎯 Quick Mixed Challenge</span>
                </button>
                <button
                  @click="activeView = 'transition'"
                  class="w-full sm:w-auto px-4 py-3 sm:py-2.5 rounded-xl bg-indigo-900 hover:bg-indigo-800 border border-indigo-800 active:scale-[0.99] text-white font-semibold text-sm transition flex items-center justify-center gap-2"
                >
                  <span>📅 View 4-Week Jumpstart Schedule</span>
                </button>
              </div>
            </div>

            <!-- Solid Overall Progress Card -->
            <div class="md:col-span-5 lg:col-span-4 bg-indigo-900 border border-indigo-800 rounded-2xl p-4 sm:p-5 space-y-3.5 sm:space-y-4">
              <div class="flex items-center justify-between">
                <span class="text-xs font-bold uppercase tracking-wider text-indigo-200">
                  Overall Readiness
                </span>
                <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-indigo-950 text-amber-300">
                  ⚡ {{ state.xp }} XP
                </span>
              </div>
              <div class="flex items-end justify-between gap-2">
                <div class="text-3xl sm:text-4xl font-extrabold">{{ overallMasteryPercent }}%</div>
                <div class="text-xs text-indigo-200 text-right">
                  {{ totalMasteredTopics }} / {{ totalTopicsCount }} Topics Mastered
                </div>
              </div>
              <div class="w-full h-3 bg-indigo-950 rounded-full overflow-hidden">
                <div
                  class="h-full bg-amber-400 rounded-full transition-all duration-500"
                  :style="{ width: overallMasteryPercent + '%' }"
                ></div>
              </div>
              <div class="flex items-center justify-between text-xs text-indigo-200 pt-1">
                <span>Badges Unlocked: {{ unlockedBadgesCount }} / 4</span>
                <button
                  @click="resetProgress"
                  class="underline hover:text-white transition py-1"
                >
                  Reset
                </button>
              </div>
            </div>
          </div>
        </section>

        <!-- Unlockable Badges Bar -->
        <section class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 shadow-sm">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-1 mb-3.5 sm:mb-4">
            <div>
              <h2 class="text-base font-bold text-slate-900">🏆 Subject Mastery Badges</h2>
              <p class="text-xs text-slate-500">
                Master all topics and score at least 4/6 on the quiz in each subject to unlock its badge.
              </p>
            </div>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-3">
            <div
              v-for="subj in subjects"
              :key="subj.id + '-badge'"
              :class="[
                'rounded-xl border p-3 sm:p-3.5 flex items-center gap-2.5 sm:gap-3 transition',
                isBadgeUnlocked(subj.id)
                  ? 'bg-amber-50 border-amber-300 shadow-sm'
                  : 'bg-slate-50 border-slate-200 opacity-70'
              ]"
            >
              <div
                :class="[
                  'w-9 h-9 sm:w-10 sm:h-10 rounded-xl flex items-center justify-center text-lg sm:text-xl shrink-0',
                  isBadgeUnlocked(subj.id) ? 'bg-amber-400 text-slate-950' : 'bg-slate-200 text-slate-500'
                ]"
              >
                {{ isBadgeUnlocked(subj.id) ? subj.badgeIcon : '🔒' }}
              </div>
              <div class="min-w-0">
                <div class="text-xs font-extrabold text-slate-900 truncate">
                  {{ subj.badgeName }}
                </div>
                <div class="text-[11px] text-slate-500 truncate">
                  {{ isBadgeUnlocked(subj.id) ? 'Unlocked!' : subj.shortTitle }}
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- 4 Core Subject Cards -->
        <section class="space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-1">
            <h2 class="text-lg sm:text-xl font-extrabold text-slate-900">Core Review Subjects</h2>
            <span class="text-xs font-medium text-slate-500">Choose a subject &amp; learning mode</span>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-4 sm:gap-5">
            <div
              v-for="subj in subjects"
              :key="subj.id"
              class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm hover:shadow-md transition flex flex-col"
            >
              <!-- Top Content (Header + Description) -->
              <div class="space-y-3">
                <div class="flex items-start justify-between gap-3">
                  <div class="flex items-start gap-3 min-w-0">
                    <!-- Subject Icon or Philippine Flag SVG -->
                    <div
                      :class="[
                        'w-11 h-11 sm:w-12 sm:h-12 rounded-2xl flex items-center justify-center text-xl sm:text-2xl font-bold shrink-0',
                        subj.iconBg
                      ]"
                    >
                      <svg
                        v-if="subj.isPhFlag"
                        class="w-7 h-5 rounded-[3px] shadow-xs"
                        viewBox="0 0 36 24"
                        aria-label="Philippine Flag"
                      >
                        <rect width="36" height="12" fill="#0038A8" />
                        <rect y="12" width="36" height="12" fill="#CE1126" />
                        <polygon points="0,0 18,12 0,24" fill="#FFFFFF" />
                        <circle cx="6.2" cy="12" r="2.3" fill="#FCD116" />
                        <circle cx="2.2" cy="4.2" r="1" fill="#FCD116" />
                        <circle cx="2.2" cy="19.8" r="1" fill="#FCD116" />
                        <circle cx="13.5" cy="12" r="1" fill="#FCD116" />
                      </svg>
                      <span v-else>{{ subj.icon }}</span>
                    </div>

                    <div class="min-w-0">
                      <h3 class="text-base sm:text-lg font-extrabold text-slate-900 leading-snug">
                        {{ subj.title }}
                      </h3>
                      <p class="text-xs text-slate-500 leading-relaxed mt-0.5">
                        {{ subj.subtitle }}
                      </p>
                    </div>
                  </div>

                  <!-- Single-line Consistent Mastery Pill -->
                  <span
                    :class="[
                      'text-xs font-bold px-3 py-1 rounded-full whitespace-nowrap shrink-0',
                      subj.pillClass
                    ]"
                  >
                    {{ getSubjectMastery(subj.id) }}% Mastered
                  </span>
                </div>

                <p class="text-sm text-slate-600 leading-relaxed">
                  {{ subj.description }}
                </p>
              </div>

              <!-- Bottom Content (Consistent Spacing for Progress + Buttons) -->
              <div class="mt-auto pt-4 space-y-3.5">
                <div class="space-y-1.5">
                  <div class="flex justify-between text-xs text-slate-500 font-medium">
                    <span>
                      {{ getMasteredTopicCount(subj.id) }} of {{ subj.topics.length }} lessons completed
                    </span>
                    <span v-if="state.quizHighScores[subj.id] !== undefined">
                      Best Quiz: {{ state.quizHighScores[subj.id] }}/{{ subj.quiz.length }}
                    </span>
                  </div>
                  <div class="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
                    <div
                      :class="['h-full rounded-full transition-all duration-500', subj.barClass]"
                      :style="{ width: getSubjectMastery(subj.id) + '%' }"
                    ></div>
                  </div>
                </div>

                <!-- Quick Mode Action Buttons -->
                <div class="grid grid-cols-3 gap-2.5 pt-3 border-t border-slate-100">
                  <button
                    @click="openSubject(subj.id, 'guide')"
                    class="px-2.5 py-2.5 rounded-xl bg-slate-100 hover:bg-indigo-50 hover:text-indigo-700 active:scale-[0.98] text-slate-700 font-semibold text-xs transition flex items-center justify-center gap-1.5"
                  >
                    <span>📖 Study</span>
                  </button>
                  <button
                    @click="openSubject(subj.id, 'flashcards')"
                    class="px-2.5 py-2.5 rounded-xl bg-slate-100 hover:bg-amber-50 hover:text-amber-800 active:scale-[0.98] text-slate-700 font-semibold text-xs transition flex items-center justify-center gap-1.5"
                  >
                    <span>🗂️ Cards</span>
                  </button>
                  <button
                    @click="openSubject(subj.id, 'quiz')"
                    class="px-2.5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 active:scale-[0.98] text-white font-semibold text-xs transition flex items-center justify-center gap-1.5 shadow-sm"
                  >
                    <span>✍️ Quiz</span>
                  </button>
                </div>
              </div>
            </div>
          </div>
        </section>
      </div>

      <!-- ==================== SUBJECT WORKSPACE VIEW ==================== -->
      <div v-else-if="activeView === 'subject' && currentSubject" class="space-y-5 sm:space-y-6">
        <!-- Breadcrumb & Subject Header -->
        <div class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-6 shadow-sm space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <button
              @click="goHome"
              class="inline-flex items-center gap-1.5 text-xs font-bold text-indigo-600 hover:text-indigo-800 self-start py-1"
            >
              <span>← Back to All Subjects</span>
            </button>

            <!-- Subject Quick Switcher -->
            <div class="grid grid-cols-4 sm:flex gap-1.5 w-full sm:w-auto">
              <button
                v-for="s in subjects"
                :key="s.id"
                @click="openSubject(s.id, activeMode)"
                :class="[
                  'px-2 sm:px-3 py-2 sm:py-1.5 rounded-lg text-[11px] sm:text-xs font-bold transition flex items-center justify-center gap-1.5 truncate',
                  s.id === currentSubject.id
                    ? 'bg-slate-900 text-white shadow-sm'
                    : 'bg-slate-100 text-slate-600 hover:bg-slate-200'
                ]"
              >
                <svg
                  v-if="s.isPhFlag"
                  class="w-3.5 h-2.5 rounded-[2px] shrink-0"
                  viewBox="0 0 36 24"
                  aria-hidden="true"
                >
                  <rect width="36" height="12" fill="#0038A8" />
                  <rect y="12" width="36" height="12" fill="#CE1126" />
                  <polygon points="0,0 18,12 0,24" fill="#FFFFFF" />
                  <circle cx="6.2" cy="12" r="2.3" fill="#FCD116" />
                </svg>
                <span v-else>{{ s.icon }}</span>
                <span>{{ s.shortTitle }}</span>
              </button>
            </div>
          </div>

          <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
            <div class="flex items-center gap-3.5 sm:gap-4">
              <div
                :class="[
                  'w-12 h-12 sm:w-14 sm:h-14 rounded-2xl flex items-center justify-center text-2xl sm:text-3xl shrink-0',
                  currentSubject.iconBg
                ]"
              >
                <svg
                  v-if="currentSubject.isPhFlag"
                  class="w-8 h-6 rounded-[3px] shadow-xs"
                  viewBox="0 0 36 24"
                  aria-label="Philippine Flag"
                >
                  <rect width="36" height="12" fill="#0038A8" />
                  <rect y="12" width="36" height="12" fill="#CE1126" />
                  <polygon points="0,0 18,12 0,24" fill="#FFFFFF" />
                  <circle cx="6.2" cy="12" r="2.3" fill="#FCD116" />
                  <circle cx="2.2" cy="4.2" r="1" fill="#FCD116" />
                  <circle cx="2.2" cy="19.8" r="1" fill="#FCD116" />
                  <circle cx="13.5" cy="12" r="1" fill="#FCD116" />
                </svg>
                <span v-else>{{ currentSubject.icon }}</span>
              </div>
              <div class="min-w-0">
                <h1 class="text-xl sm:text-2xl font-extrabold text-slate-900">
                  {{ currentSubject.title }}
                </h1>
                <p class="text-xs sm:text-sm text-slate-500">{{ currentSubject.subtitle }}</p>
              </div>
            </div>

            <!-- Mode Selector Tabs -->
            <div class="grid grid-cols-3 lg:inline-flex p-1 rounded-xl bg-slate-100 border border-slate-200 w-full lg:w-auto">
              <button
                @click="switchMode('guide')"
                :class="[
                  'px-2.5 sm:px-4 py-2.5 sm:py-2 rounded-lg text-xs sm:text-sm font-bold transition text-center',
                  activeMode === 'guide'
                    ? 'bg-white text-indigo-700 shadow-sm'
                    : 'text-slate-600 hover:text-slate-900'
                ]"
              >
                📖 <span class="hidden sm:inline">Study </span>Guide
              </button>
              <button
                @click="switchMode('flashcards')"
                :class="[
                  'px-2.5 sm:px-4 py-2.5 sm:py-2 rounded-lg text-xs sm:text-sm font-bold transition text-center',
                  activeMode === 'flashcards'
                    ? 'bg-white text-indigo-700 shadow-sm'
                    : 'text-slate-600 hover:text-slate-900'
                ]"
              >
                🗂️ Cards ({{ currentSubject.flashcards.length }})
              </button>
              <button
                @click="switchMode('quiz')"
                :class="[
                  'px-2.5 sm:px-4 py-2.5 sm:py-2 rounded-lg text-xs sm:text-sm font-bold transition text-center',
                  activeMode === 'quiz'
                    ? 'bg-white text-indigo-700 shadow-sm'
                    : 'text-slate-600 hover:text-slate-900'
                ]"
              >
                ✍️ Quiz ({{ currentSubject.quiz.length }})
              </button>
            </div>
          </div>
        </div>

        <!-- MODE 1: INTERACTIVE STUDY GUIDE -->
        <div v-if="activeMode === 'guide'" class="space-y-4">
          <div
            v-if="currentSubject.studyStrategy"
            class="rounded-2xl bg-amber-50 border border-amber-200 p-4 sm:p-5 flex items-start gap-3"
          >
            <span class="text-xl shrink-0">💡</span>
            <div>
              <h3 class="text-sm font-extrabold text-amber-900">Recommended Study Strategy</h3>
              <p class="text-xs sm:text-sm text-amber-800 mt-0.5 leading-relaxed">
                {{ currentSubject.studyStrategy }}
              </p>
            </div>
          </div>

          <!-- Accordion Topic Cards -->
          <div
            v-for="(topic, idx) in currentSubject.topics"
            :key="topic.id"
            class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden transition"
          >
            <button
              @click="toggleTopicExpand(topic.id)"
              class="w-full px-4 sm:px-5 py-4 flex items-center justify-between gap-3 text-left hover:bg-slate-50 transition"
            >
              <div class="flex items-center gap-3 min-w-0">
                <span
                  :class="[
                    'w-8 h-8 rounded-lg flex items-center justify-center text-xs font-extrabold shrink-0',
                    state.masteredTopics[topic.id]
                      ? 'bg-emerald-100 text-emerald-700'
                      : 'bg-slate-100 text-slate-600'
                  ]"
                >
                  {{ state.masteredTopics[topic.id] ? '✓' : idx + 1 }}
                </span>
                <div class="min-w-0">
                  <span class="block text-[11px] font-bold uppercase tracking-wider text-indigo-600 truncate">
                    {{ topic.category }}
                  </span>
                  <h3 class="text-sm sm:text-lg font-extrabold text-slate-900 leading-snug">
                    {{ topic.title }}
                  </h3>
                </div>
              </div>
              <div class="flex items-center gap-2 sm:gap-3 shrink-0">
                <span
                  v-if="state.masteredTopics[topic.id]"
                  class="hidden sm:inline-block text-xs font-bold px-2.5 py-1 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200"
                >
                  Mastered
                </span>
                <span class="w-7 h-7 rounded-lg bg-slate-100 flex items-center justify-center text-slate-500 text-base font-bold">
                  {{ expandedTopics[topic.id] ? '−' : '+' }}
                </span>
              </div>
            </button>

            <div
              v-if="expandedTopics[topic.id]"
              class="px-4 sm:px-5 pb-5 sm:pb-6 pt-3 border-t border-slate-100 space-y-4 sm:space-y-5"
            >
              <p class="text-sm text-slate-700 leading-relaxed">
                {{ topic.summary }}
              </p>

              <!-- Key Concepts / Bullet Points -->
              <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
                <div
                  v-for="(point, pIdx) in topic.keyPoints"
                  :key="pIdx"
                  class="p-3.5 sm:p-4 rounded-xl bg-slate-50 border border-slate-200/80 space-y-1"
                >
                  <div class="text-xs font-extrabold text-slate-900">{{ point.label }}</div>
                  <div class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                    {{ point.detail }}
                  </div>
                </div>
              </div>

              <!-- Grade 6 to 7 Bridge Note -->
              <div class="p-3.5 sm:p-4 rounded-xl bg-indigo-50/70 border border-indigo-100 text-xs sm:text-sm text-indigo-900 leading-relaxed">
                <strong class="font-bold">🌉 Grade 6 → Grade 7 Bridge Tip:</strong>
                {{ topic.bridgeTip }}
              </div>

              <!-- Embedded Mini Quick Check -->
              <div class="p-4 rounded-xl bg-slate-900 text-white space-y-3">
                <div class="flex flex-wrap items-center justify-between gap-2">
                  <span class="text-xs font-extrabold uppercase tracking-wider text-amber-300">
                    ⚡ Quick Check
                  </span>
                  <span
                    v-if="quickCheckAnswers[topic.id] !== undefined"
                    class="text-xs font-bold"
                    :class="
                      quickCheckAnswers[topic.id] === topic.quickCheck.answer
                        ? 'text-emerald-400'
                        : 'text-rose-400'
                    "
                  >
                    {{
                      quickCheckAnswers[topic.id] === topic.quickCheck.answer
                        ? 'Correct! +15 XP'
                        : 'Review the explanation below'
                    }}
                  </span>
                </div>
                <p class="text-sm font-semibold leading-snug">{{ topic.quickCheck.question }}</p>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                  <button
                    v-for="(opt, oIdx) in topic.quickCheck.options"
                    :key="oIdx"
                    @click="answerQuickCheck(topic, oIdx)"
                    :class="[
                      'px-3.5 py-3 sm:py-2.5 rounded-lg text-left text-xs sm:text-sm font-medium border transition',
                      quickCheckAnswers[topic.id] === undefined
                        ? 'bg-white/10 border-white/15 hover:bg-white/20 text-white'
                        : oIdx === topic.quickCheck.answer
                        ? 'bg-emerald-600 border-emerald-400 text-white font-bold'
                        : quickCheckAnswers[topic.id] === oIdx
                        ? 'bg-rose-600 border-rose-400 text-white'
                        : 'bg-white/5 border-white/10 text-slate-400'
                    ]"
                  >
                    {{ opt }}
                  </button>
                </div>
                <p
                  v-if="quickCheckAnswers[topic.id] !== undefined"
                  class="text-xs text-slate-300 bg-white/10 p-3 rounded-lg leading-relaxed"
                >
                  <strong>Explanation:</strong> {{ topic.quickCheck.explanation }}
                </p>
              </div>

              <!-- Mark as Mastered Action -->
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pt-2">
                <span class="text-xs text-slate-500">
                  Finished reviewing this lesson?
                </span>
                <button
                  @click="toggleMasteredTopic(topic.id)"
                  :class="[
                    'w-full sm:w-auto px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition flex items-center justify-center gap-2',
                    state.masteredTopics[topic.id]
                      ? 'bg-emerald-100 text-emerald-800 border border-emerald-300'
                      : 'bg-indigo-600 hover:bg-indigo-700 text-white shadow-sm'
                  ]"
                >
                  <span>
                    {{
                      state.masteredTopics[topic.id]
                        ? '✓ Marked as Mastered'
                        : 'Mark Topic as Mastered (+25 XP)'
                    }}
                  </span>
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- MODE 2: 3D FLIP FLASHCARDS -->
        <div v-else-if="activeMode === 'flashcards'" class="max-w-2xl mx-auto space-y-5 sm:space-y-6 py-1 sm:py-2">
          <div class="flex flex-wrap items-center justify-between gap-2 text-xs sm:text-sm">
            <span class="font-bold text-slate-600">
              Card {{ currentCardIndex + 1 }} of {{ activeDeck.length }}
            </span>
            <div class="flex items-center gap-2 sm:gap-3">
              <span class="px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-800 font-bold text-xs">
                ✓ Got It: {{ cardStats.gotIt }}
              </span>
              <span class="px-2.5 py-1 rounded-full bg-amber-100 text-amber-800 font-bold text-xs">
                ↻ Review: {{ cardStats.review }}
              </span>
              <button
                @click="shuffleDeck"
                class="px-3 py-1.5 rounded-lg bg-slate-200 hover:bg-slate-300 text-slate-800 font-bold text-xs transition"
              >
                🔀 Shuffle
              </button>
            </div>
          </div>

          <!-- 3D Flip Card Container -->
          <div
            @click="isCardFlipped = !isCardFlipped"
            class="flip-card min-h-[20rem] sm:min-h-[22rem] w-full cursor-pointer select-none"
          >
            <div :class="['flip-card-inner', { 'is-flipped': isCardFlipped }]">
              <!-- Front Face -->
              <div
                class="flip-card-face bg-white border-2 border-slate-200 rounded-3xl p-5 sm:p-8 shadow-md flex flex-col justify-between"
              >
                <div class="flex items-center justify-between gap-2">
                  <span class="text-xs font-extrabold uppercase tracking-wider text-indigo-600">
                    {{ currentFlashcard.tag }}
                  </span>
                  <span class="text-[11px] sm:text-xs text-slate-400 font-medium">
                    Tap card to flip ↻
                  </span>
                </div>
                <div class="text-center my-auto px-1 sm:px-3 py-4">
                  <h3 class="text-lg sm:text-2xl font-extrabold text-slate-900 leading-snug">
                    {{ currentFlashcard.front }}
                  </h3>
                </div>
                <div class="text-center text-[11px] sm:text-xs text-slate-400">
                  Think of the answer or example before flipping
                </div>
              </div>

              <!-- Back Face -->
              <div
                class="flip-card-face flip-card-back bg-indigo-950 text-white rounded-3xl p-5 sm:p-8 shadow-md flex flex-col justify-between overflow-y-auto"
              >
                <div class="flex items-center justify-between gap-2">
                  <span class="text-xs font-extrabold uppercase tracking-wider text-amber-300">
                    Answer &amp; Example
                  </span>
                  <span class="text-[11px] sm:text-xs text-indigo-200">Tap to flip back ↺</span>
                </div>
                <div class="space-y-3 my-auto py-3">
                  <p class="text-sm sm:text-lg font-bold leading-relaxed">
                    {{ currentFlashcard.back }}
                  </p>
                  <div
                    v-if="currentFlashcard.example"
                    class="p-3 rounded-xl bg-indigo-900 border border-indigo-800 text-xs sm:text-sm text-indigo-100 leading-relaxed"
                  >
                    <strong>Example:</strong> {{ currentFlashcard.example }}
                  </div>
                </div>
                <div class="text-center text-[11px] sm:text-xs text-indigo-200">
                  Rate your recall below
                </div>
              </div>
            </div>
          </div>

          <!-- Flashcard Controls -->
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
            <button
              @click="prevCard"
              class="order-3 sm:order-1 px-4 py-3 rounded-xl bg-white border border-slate-200 hover:bg-slate-100 text-slate-700 font-bold text-xs sm:text-sm transition"
            >
              ← Previous
            </button>
            <button
              @click="markCard('review')"
              class="order-1 sm:order-2 px-4 py-3 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 font-bold text-xs sm:text-sm transition"
            >
              ↻ Needs Review
            </button>
            <button
              @click="markCard('gotIt')"
              class="order-2 sm:order-3 px-4 py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs sm:text-sm transition shadow-sm"
            >
              ✓ Got It! (+10 XP)
            </button>
            <button
              @click="nextCard"
              class="order-4 sm:order-4 px-4 py-3 rounded-xl bg-white border border-slate-200 hover:bg-slate-100 text-slate-700 font-bold text-xs sm:text-sm transition"
            >
              Next →
            </button>
          </div>
        </div>

        <!-- MODE 3: QUIZ & INSTANT TUTOR -->
        <div v-else-if="activeMode === 'quiz'" class="max-w-3xl mx-auto">
          <div
            v-if="!quizCompleted"
            class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-8 shadow-sm space-y-5 sm:space-y-6"
          >
            <!-- Quiz Progress Header -->
            <div class="space-y-2">
              <div class="flex items-center justify-between text-xs font-bold text-slate-500">
                <span>
                  Question {{ quizIndex + 1 }} of {{ activeQuizQuestions.length }}
                </span>
                <span>Score: {{ quizScore }}</span>
              </div>
              <div class="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
                <div
                  class="h-full bg-indigo-600 rounded-full transition-all duration-300"
                  :style="{
                    width: ((quizIndex + 1) / activeQuizQuestions.length) * 100 + '%'
                  }"
                ></div>
              </div>
            </div>

            <!-- Question Stem -->
            <div class="space-y-2">
              <span
                class="inline-block text-[11px] font-extrabold uppercase tracking-wider px-2.5 py-0.5 rounded-full bg-indigo-50 text-indigo-700"
              >
                {{ currentQuizQuestion.topicTag }}
              </span>
              <h3 class="text-base sm:text-xl font-extrabold text-slate-900 leading-snug">
                {{ currentQuizQuestion.question }}
              </h3>
            </div>

            <!-- Options -->
            <div class="space-y-2.5">
              <button
                v-for="(option, oIdx) in currentQuizQuestion.options"
                :key="oIdx"
                @click="selectQuizOption(oIdx)"
                :disabled="quizSelectedOption !== null"
                :class="[
                  'w-full p-3.5 sm:p-4 rounded-xl border-2 text-left text-sm font-semibold transition flex items-center justify-between gap-3',
                  quizSelectedOption === null
                    ? 'border-slate-200 hover:border-indigo-400 hover:bg-indigo-50/40 text-slate-800'
                    : oIdx === currentQuizQuestion.answer
                    ? 'border-emerald-500 bg-emerald-50 text-emerald-950'
                    : quizSelectedOption === oIdx
                    ? 'border-rose-500 bg-rose-50 text-rose-950'
                    : 'border-slate-100 bg-slate-50 text-slate-400'
                ]"
              >
                <div class="flex items-start sm:items-center gap-3 min-w-0">
                  <span
                    class="w-7 h-7 rounded-lg bg-white border border-slate-200 flex items-center justify-center text-xs font-extrabold shrink-0 mt-0.5 sm:mt-0"
                  >
                    {{ ['A', 'B', 'C', 'D'][oIdx] }}
                  </span>
                  <span class="leading-snug">{{ option }}</span>
                </div>
                <span
                  v-if="quizSelectedOption !== null && oIdx === currentQuizQuestion.answer"
                  class="shrink-0"
                >
                  ✅
                </span>
                <span
                  v-else-if="
                    quizSelectedOption === oIdx && oIdx !== currentQuizQuestion.answer
                  "
                  class="shrink-0"
                >
                  ❌
                </span>
              </button>
            </div>

            <!-- Instant Tutor Explanation Box -->
            <div
              v-if="quizSelectedOption !== null"
              :class="[
                'p-4 rounded-xl border space-y-1.5',
                quizSelectedOption === currentQuizQuestion.answer
                  ? 'bg-emerald-50/80 border-emerald-200 text-emerald-950'
                  : 'bg-amber-50 border-amber-200 text-amber-950'
              ]"
            >
              <div class="text-xs font-extrabold uppercase tracking-wider">
                {{
                  quizSelectedOption === currentQuizQuestion.answer
                    ? '🎉 Tumpak! (+20 XP)'
                    : '📘 Instant Tutor Explanation'
                }}
              </div>
              <p class="text-xs sm:text-sm leading-relaxed">
                {{ currentQuizQuestion.explanation }}
              </p>
            </div>

            <!-- Next Button -->
            <div class="flex justify-end pt-1">
              <button
                v-if="quizSelectedOption !== null"
                @click="nextQuizQuestion"
                class="w-full sm:w-auto px-6 py-3 sm:py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-sm shadow transition"
              >
                {{
                  quizIndex + 1 < activeQuizQuestions.length
                    ? 'Next Question →'
                    : 'Finish & See Results'
                }}
              </button>
            </div>
          </div>

          <!-- Quiz Summary Screen -->
          <div
            v-else
            class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-8 shadow-sm space-y-6"
          >
            <div class="text-center space-y-2 py-2">
              <div class="text-5xl">
                {{ quizScore / activeQuizQuestions.length >= 0.75 ? '🏆' : '💪' }}
              </div>
              <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900">Quiz Complete!</h2>
              <p class="text-sm text-slate-600">
                You scored
                <strong class="text-indigo-700 text-base">
                  {{ quizScore }} out of {{ activeQuizQuestions.length }}
                </strong>
                ({{ Math.round((quizScore / activeQuizQuestions.length) * 100) }}%)
              </p>
            </div>

            <!-- Answer Breakdown -->
            <div class="space-y-3 border-t border-slate-100 pt-5">
              <h3 class="text-sm font-extrabold text-slate-900">Review Your Answers</h3>
              <div
                v-for="(item, idx) in quizHistory"
                :key="idx"
                class="p-3.5 sm:p-4 rounded-xl border text-sm space-y-1.5"
                :class="
                  item.isCorrect
                    ? 'bg-emerald-50/50 border-emerald-200'
                    : 'bg-rose-50/50 border-rose-200'
                "
              >
                <div class="flex items-start justify-between gap-2 font-bold text-slate-900 text-xs sm:text-sm">
                  <span>{{ idx + 1 }}. {{ item.question }}</span>
                  <span class="shrink-0">{{ item.isCorrect ? '✅' : '❌' }}</span>
                </div>
                <p class="text-xs text-slate-600">
                  <strong>Correct Answer:</strong> {{ item.options[item.answer] }}
                </p>
                <p class="text-xs text-slate-600 leading-relaxed">
                  <strong>Why:</strong> {{ item.explanation }}
                </p>
              </div>
            </div>

            <div class="flex flex-col sm:flex-row justify-center gap-2.5 sm:gap-3 pt-2">
              <button
                @click="restartQuiz"
                class="w-full sm:w-auto px-5 py-3 sm:py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-sm transition"
              >
                ↻ Retake Quiz
              </button>
              <button
                @click="goHome"
                class="w-full sm:w-auto px-5 py-3 sm:py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 font-bold text-sm transition"
              >
                Back to Dashboard
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- ==================== MIXED CHALLENGE VIEW ==================== -->
      <div v-else-if="activeView === 'mixed'" class="max-w-3xl mx-auto space-y-5 sm:space-y-6">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <button
            @click="goHome"
            class="text-xs font-bold text-indigo-600 hover:text-indigo-800 py-1"
          >
            ← Back to Dashboard
          </button>
          <span class="text-[11px] sm:text-xs font-extrabold uppercase tracking-wider px-3 py-1 rounded-full bg-amber-100 text-amber-900">
            🎯 Mixed Diagnostic Challenge
          </span>
        </div>

        <div
          v-if="!quizCompleted"
          class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-8 shadow-sm space-y-5 sm:space-y-6"
        >
          <div class="space-y-2">
            <div class="flex items-center justify-between text-xs font-bold text-slate-500">
              <span>Question {{ quizIndex + 1 }} of {{ activeQuizQuestions.length }}</span>
              <span>Score: {{ quizScore }}</span>
            </div>
            <div class="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
              <div
                class="h-full bg-amber-500 rounded-full transition-all duration-300"
                :style="{
                  width: ((quizIndex + 1) / activeQuizQuestions.length) * 100 + '%'
                }"
              ></div>
            </div>
          </div>

          <div class="space-y-2">
            <span
              class="inline-block text-[11px] font-extrabold uppercase tracking-wider px-2.5 py-0.5 rounded-full bg-slate-900 text-amber-300"
            >
              {{ currentQuizQuestion.subjectName }} • {{ currentQuizQuestion.topicTag }}
            </span>
            <h3 class="text-base sm:text-xl font-extrabold text-slate-900 leading-snug">
              {{ currentQuizQuestion.question }}
            </h3>
          </div>

          <div class="space-y-2.5">
            <button
              v-for="(option, oIdx) in currentQuizQuestion.options"
              :key="oIdx"
              @click="selectQuizOption(oIdx)"
              :disabled="quizSelectedOption !== null"
              :class="[
                'w-full p-3.5 sm:p-4 rounded-xl border-2 text-left text-sm font-semibold transition flex items-center justify-between gap-3',
                quizSelectedOption === null
                  ? 'border-slate-200 hover:border-indigo-400 hover:bg-indigo-50/40 text-slate-800'
                  : oIdx === currentQuizQuestion.answer
                  ? 'border-emerald-500 bg-emerald-50 text-emerald-950'
                  : quizSelectedOption === oIdx
                  ? 'border-rose-500 bg-rose-50 text-rose-950'
                  : 'border-slate-100 bg-slate-50 text-slate-400'
              ]"
            >
              <div class="flex items-start sm:items-center gap-3 min-w-0">
                <span
                  class="w-7 h-7 rounded-lg bg-white border border-slate-200 flex items-center justify-center text-xs font-extrabold shrink-0 mt-0.5 sm:mt-0"
                >
                  {{ ['A', 'B', 'C', 'D'][oIdx] }}
                </span>
                <span class="leading-snug">{{ option }}</span>
              </div>
              <span
                v-if="quizSelectedOption !== null && oIdx === currentQuizQuestion.answer"
                class="shrink-0"
              >
                ✅
              </span>
              <span
                v-else-if="quizSelectedOption === oIdx && oIdx !== currentQuizQuestion.answer"
                class="shrink-0"
              >
                ❌
              </span>
            </button>
          </div>

          <div
            v-if="quizSelectedOption !== null"
            class="p-4 rounded-xl bg-slate-900 text-white space-y-1.5"
          >
            <div class="text-xs font-extrabold uppercase tracking-wider text-amber-300">
              {{
                quizSelectedOption === currentQuizQuestion.answer
                  ? '🎉 Correct! (+20 XP)'
                  : '📘 Step-by-Step Explanation'
              }}
            </div>
            <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
              {{ currentQuizQuestion.explanation }}
            </p>
          </div>

          <div class="flex justify-end">
            <button
              v-if="quizSelectedOption !== null"
              @click="nextQuizQuestion"
              class="w-full sm:w-auto px-6 py-3 sm:py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-sm shadow transition"
            >
              {{
                quizIndex + 1 < activeQuizQuestions.length
                  ? 'Next Question →'
                  : 'View Diagnostic Score'
              }}
            </button>
          </div>
        </div>

        <div
          v-else
          class="bg-white rounded-2xl border border-slate-200 p-6 sm:p-8 shadow-sm space-y-6 text-center"
        >
          <div class="text-5xl">🎯</div>
          <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900">Mixed Diagnostic Challenge Complete!</h2>
          <p class="text-base text-slate-600">
            Final Score:
            <strong class="text-indigo-700">
              {{ quizScore }} / {{ activeQuizQuestions.length }}
            </strong>
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-2.5 sm:gap-3">
            <button
              @click="startMixedChallenge"
              class="w-full sm:w-auto px-5 py-3 sm:py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-bold text-sm transition"
            >
              ↻ New Mixed Set
            </button>
            <button
              @click="goHome"
              class="w-full sm:w-auto px-5 py-3 sm:py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 font-bold text-sm transition"
            >
              Back to Home
            </button>
          </div>
        </div>
      </div>

      <!-- ==================== GRADE 7 TRANSITION PLAN VIEW ==================== -->
      <div v-else-if="activeView === 'transition'" class="space-y-5 sm:space-y-6">
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-8 shadow-sm space-y-3 sm:space-y-4">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-indigo-50 text-indigo-700 text-xs font-bold">
            🌉 Bridging Elementary to Junior High School
          </div>
          <h1 class="text-xl sm:text-3xl font-extrabold text-slate-900">
            Unlad Aral 4-Week Jumpstart Schedule &amp; Readiness Guide
          </h1>
          <p class="text-sm sm:text-base text-slate-600 leading-relaxed max-w-3xl">
            Designed as a universal, stigma-free head start for all incoming Grade 7 learners:
            review core Grades 4–6 concepts in <strong>30-minute daily sessions</strong> across the
            first four weeks of Junior High School before tackling heavier subject loads.
          </p>
        </div>

        <!-- 4-Week Schedule Grid -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div
            v-for="week in jumpstartWeeks"
            :key="week.week"
            class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3"
          >
            <div class="flex items-center justify-between gap-2">
              <span class="text-xs font-extrabold uppercase tracking-wider text-indigo-600">
                {{ week.week }}
              </span>
              <span class="text-xs font-semibold px-2.5 py-0.5 rounded-full bg-slate-100 text-slate-600">
                30 mins / day
              </span>
            </div>
            <h3 class="text-base sm:text-lg font-extrabold text-slate-900">{{ week.focus }}</h3>
            <ul class="space-y-2 text-xs sm:text-sm text-slate-600">
              <li v-for="(item, i) in week.activities" :key="i" class="flex items-start gap-2">
                <span class="text-indigo-500 font-bold">•</span>
                <span>{{ item }}</span>
              </li>
            </ul>
          </div>
        </div>

        <!-- Interactive Grade 7 Readiness Checklist -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h2 class="text-base sm:text-lg font-extrabold text-slate-900">
                ✅ Incoming Grade 7 Student Readiness Checklist
              </h2>
              <p class="text-xs text-slate-500">
                Check off habits and preparation steps as you complete them (+15 XP each).
              </p>
            </div>
            <span class="text-xs font-bold px-3 py-1 rounded-full bg-emerald-100 text-emerald-800">
              {{ completedChecklistCount }} / {{ readinessChecklist.length }} Done
            </span>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
            <label
              v-for="item in readinessChecklist"
              :key="item.id"
              @click.prevent="toggleChecklistItem(item.id)"
              :class="[
                'p-4 rounded-xl border cursor-pointer transition flex items-start gap-3',
                state.checklist[item.id]
                  ? 'bg-emerald-50/60 border-emerald-300'
                  : 'bg-slate-50 border-slate-200 hover:bg-slate-100'
              ]"
            >
              <input
                type="checkbox"
                :checked="!!state.checklist[item.id]"
                class="mt-1 h-4 w-4 rounded text-indigo-600 focus:ring-indigo-500 shrink-0"
              />
              <div>
                <div class="text-sm font-bold text-slate-900">{{ item.title }}</div>
                <div class="text-xs text-slate-600 mt-0.5 leading-relaxed">{{ item.desc }}</div>
              </div>
            </label>
          </div>
        </div>
      </div>
    </main>

    <!-- Mobile Sticky Bottom Navigation Bar (Phones < 768px) -->
    <nav
      class="md:hidden fixed bottom-0 inset-x-0 z-30 bg-white/95 backdrop-blur border-t border-slate-200 pb-[env(safe-area-inset-bottom)]"
    >
      <div class="grid grid-cols-4 h-16">
        <button
          @click="goHome"
          :class="[
            'flex flex-col items-center justify-center gap-0.5 text-[11px] font-bold transition',
            activeView === 'dashboard' ? 'text-indigo-600' : 'text-slate-500 hover:text-slate-800'
          ]"
        >
          <span class="text-base">🏠</span>
          <span>Home</span>
        </button>
        <button
          @click="openSubject(currentSubjectId, activeMode)"
          :class="[
            'flex flex-col items-center justify-center gap-0.5 text-[11px] font-bold transition',
            activeView === 'subject' ? 'text-indigo-600' : 'text-slate-500 hover:text-slate-800'
          ]"
        >
          <span class="text-base">📚</span>
          <span>Subjects</span>
        </button>
        <button
          @click="startMixedChallenge"
          :class="[
            'flex flex-col items-center justify-center gap-0.5 text-[11px] font-bold transition',
            activeView === 'mixed' ? 'text-amber-600' : 'text-slate-500 hover:text-slate-800'
          ]"
        >
          <span class="text-base">🎯</span>
          <span>Mixed Quiz</span>
        </button>
        <button
          @click="activeView = 'transition'"
          :class="[
            'flex flex-col items-center justify-center gap-0.5 text-[11px] font-bold transition',
            activeView === 'transition' ? 'text-indigo-600' : 'text-slate-500 hover:text-slate-800'
          ]"
        >
          <span class="text-base">📅</span>
          <span>G7 Plan</span>
        </button>
      </div>
    </nav>

    <!-- Footer -->
    <footer class="border-t border-slate-200 bg-white mt-8 sm:mt-12">
      <div
        class="max-w-6xl mx-auto px-4 sm:px-6 py-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500 text-center sm:text-left"
      >
        <div>
          <strong>Unlad Aral: Grade 7 Jumpstart Kit</strong> • Interactive Digital Prototype
        </div>
        <div>
          ADMU SOCSC 14-L Group 3 Community Engagement Program Proposal
        </div>
      </div>
    </footer>

    <!-- About CEP Modal -->
    <div
      v-if="showAboutModal"
      @click.self="showAboutModal = false"
      class="fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-sm flex items-center justify-center p-4"
    >
      <div class="bg-white rounded-2xl max-w-lg w-full p-5 sm:p-7 shadow-xl space-y-4 max-h-[90vh] overflow-y-auto">
        <div class="flex items-start justify-between gap-4">
          <div>
            <span class="text-xs font-extrabold uppercase tracking-wider text-indigo-600">
              Community Engagement Program (CEP)
            </span>
            <h2 class="text-lg sm:text-xl font-extrabold text-slate-900 mt-0.5">
              About Unlad Aral
            </h2>
          </div>
          <button
            @click="showAboutModal = false"
            class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-600 font-bold shrink-0"
          >
            ✕
          </button>
        </div>

        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
          <strong>Unlad Aral</strong> is a proposed Grade 6-to-Grade 7 academic bridge initiative
          designed to address learning gaps caused by mass promotion in Philippine basic education.
          Combining a free, standardized Grades 4–6 reviewer with daily 30-minute review sessions
          during the first four weeks of Grade 7, it equips incoming junior high school students with
          foundational literacy, numeracy, and scientific reasoning skills.
        </p>

        <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 text-xs text-slate-600 space-y-1">
          <div class="font-bold text-slate-900">Ateneo de Manila University • SOCSC 14-L (Group 3)</div>
          <div>Moira Bongcayao • Jienzen Chua • Lance De Guzman</div>
          <div>Sofia Selena Lim • Cliff Pua • Mishka Sy</div>
          <div class="text-slate-500 pt-1">Submitted to Dr. Pilar Preciousa P. Berse</div>
        </div>

        <div class="flex justify-end pt-2">
          <button
            @click="showAboutModal = false"
            class="w-full sm:w-auto px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-xs sm:text-sm"
          >
            Close
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted, watch } from 'vue'

const STORAGE_KEY = 'unlad_aral_reviewer_v1'

const state = reactive({
  xp: 0,
  masteredTopics: {},
  quizHighScores: {},
  checklist: {}
})

const activeView = ref('dashboard') // 'dashboard' | 'subject' | 'mixed' | 'transition'
const currentSubjectId = ref('english')
const activeMode = ref('guide') // 'guide' | 'flashcards' | 'quiz'
const showAboutModal = ref(false)

// Study guide UI state
const expandedTopics = reactive({})
const quickCheckAnswers = reactive({})

// Flashcard UI state
const activeDeck = ref([])
const currentCardIndex = ref(0)
const isCardFlipped = ref(false)
const cardStats = reactive({ gotIt: 0, review: 0 })

// Quiz UI state
const activeQuizQuestions = ref([])
const quizIndex = ref(0)
const quizSelectedOption = ref(null)
const quizScore = ref(0)
const quizCompleted = ref(false)
const quizHistory = ref([])

const subjects = [
  {
    id: 'english',
    shortTitle: 'English',
    title: 'English Reviewer',
    subtitle: 'Grammar, Reading Comprehension & Vocabulary',
    icon: '📘',
    iconBg: 'bg-blue-100 text-blue-700',
    pillClass: 'bg-blue-50 text-blue-700 border border-blue-200',
    barClass: 'bg-blue-600',
    badgeName: 'Wordsmith',
    badgeIcon: '🖋️',
    description:
      'Build mastery in parts of speech, verb tenses, subject-verb agreement, active/passive voice, reading comprehension, and vocabulary strategies.',
    studyStrategy:
      'Read diverse materials daily—news articles, short stories, and essays. Practice identifying main ideas and summarizing paragraphs in your own words.',
    topics: [
      {
        id: 'eng-grammar',
        category: 'Grammar and Sentence Structure',
        title: 'Parts of Speech & Verb Tenses',
        summary:
          'Every English sentence relies on parts of speech working together and accurate verb tenses to show when an action happens.',
        keyPoints: [
          {
            label: 'Core Parts of Speech',
            detail:
              'Nouns name people/places/things (student, Manila); Verbs show action or state (study, is); Adjectives describe nouns (diligent); Adverbs modify verbs/adjectives (carefully, very).'
          },
          {
            label: 'Simple Verb Tenses',
            detail:
              'Simple Present expresses habits/facts ("She reads daily."); Simple Past shows completed actions ("She read yesterday."); Simple Future states upcoming actions ("She will read tomorrow.").'
          }
        ],
        bridgeTip:
          'In Grade 7 essays and lab reports, keeping your verb tense consistent within a paragraph prevents confusion.',
        quickCheck: {
          question:
            'Identify the adverb in the sentence: "The incoming Grade 7 students answered the diagnostic test confidently."',
          options: ['incoming', 'diagnostic', 'answered', 'confidently'],
          answer: 3,
          explanation:
            '"Confidently" is an adverb modifying the verb "answered" by telling how the students answered.'
        }
      },
      {
        id: 'eng-agreement-voice',
        category: 'Grammar and Sentence Structure',
        title: 'Subject-Verb Agreement, Voice & Speech',
        summary:
          'Subjects and verbs must match in number, while voice and speech help you shift focus or report what others said.',
        keyPoints: [
          {
            label: 'Subject-Verb Agreement',
            detail:
              'Singular subjects take singular verbs ("The teacher explains"); plural subjects take plural verbs ("The teachers explain"). Ignore intervening phrases ("The box of books is heavy.").'
          },
          {
            label: 'Active vs. Passive Voice',
            detail:
              'Active: Subject performs the action ("DepEd distributed the reviewers."). Passive: Subject receives the action ("The reviewers were distributed by DepEd.").'
          },
          {
            label: 'Direct vs. Indirect Speech',
            detail:
              'Direct quotes exact words: Ana said, "I am ready." Indirect reports the message: Ana said that she was ready.'
          }
        ],
        bridgeTip:
          'Junior high science and journalism classes heavily test active-to-passive transformations and reported speech.',
        quickCheck: {
          question: 'Which sentence follows correct subject-verb agreement?',
          options: [
            'Each of the students have a copy of the reviewer.',
            'The group of Grade 7 learners is excited for high school.',
            'Neither the teacher nor the students was late.',
            'The books on the shelf needs dusting.'
          ],
          answer: 1,
          explanation:
            'The singular collective noun "group" is the true subject, so it takes the singular verb "is".'
        }
      },
      {
        id: 'eng-reading',
        category: 'Reading Comprehension',
        title: 'Main Ideas, Inferences, Context Clues & Literary Devices',
        summary:
          'Strong readers go beyond literal words to uncover main points, implied meanings, author tone, and figurative expression.',
        keyPoints: [
          {
            label: 'Main Idea & Supporting Details',
            detail:
              'The main idea is the central point of a paragraph; supporting details provide facts, examples, or reasons that prove it.'
          },
          {
            label: 'Inferences & Context Clues',
            detail:
              'Inferences combine text clues + prior knowledge to make logical predictions. Context clues (synonyms, antonyms, examples) reveal unfamiliar word meanings.'
          },
          {
            label: "Author's Purpose, Tone & Literary Devices",
            detail:
              'Purpose: to inform, persuade, or entertain. Tone: author’s attitude (serious, hopeful, critical). Literary devices include simile ("as brave as a lion"), metaphor, and personification.'
          }
        ],
        bridgeTip:
          'When answering reading comprehension passages, underline the topic sentence first and look for clue words around unfamiliar vocabulary.',
        quickCheck: {
          question:
            '"Despite the torrential rain that flooded the streets, Maya trudged onward, determined not to miss her first day." What does "torrential" most likely mean?',
          options: ['Light and gentle', 'Heavy and pouring', 'Warm and sunny', 'Brief and rare'],
          answer: 1,
          explanation:
            'The context clue "that flooded the streets" shows that "torrential" means extremely heavy and pouring.'
        }
      },
      {
        id: 'eng-vocab',
        category: 'Vocabulary Development',
        title: 'Synonyms, Antonyms, Homonyms, Idioms & Word Parts',
        summary:
          'Expanding your word bank helps you understand complex high school textbooks across all subjects.',
        keyPoints: [
          {
            label: 'Synonyms, Antonyms & Homophones',
            detail:
              'Synonyms have similar meanings (begin/commence); Antonyms are opposites (expand/shrink); Homophones sound alike but differ in spelling/meaning (their/there/they’re).'
          },
          {
            label: 'Idioms & Figurative Language',
            detail:
              'Idioms have non-literal meanings: "hit the books" means to study hard; "a piece of cake" means very easy.'
          },
          {
            label: 'Root Words, Prefixes & Suffixes',
            detail:
              'Prefix "un-" (not) + root "predict" + suffix "-able" (capable of) = "unpredictable" (not capable of being predicted).'
          }
        ],
        bridgeTip:
          'Breaking long science and social studies words into prefixes, roots, and suffixes lets you decode new terms without a dictionary.',
        quickCheck: {
          question: 'What does the prefix "anti-" in "antidote" or "antisocial" mean?',
          options: ['Before', 'Against or opposite', 'Together', 'Under'],
          answer: 1,
          explanation: 'The prefix "anti-" means against or opposite (e.g., an antidote works against a poison).'
        }
      }
    ],
    flashcards: [
      {
        tag: 'Parts of Speech',
        front: 'What is the difference between an adjective and an adverb?',
        back: 'An adjective describes a noun or pronoun, while an adverb modifies a verb, an adjective, or another adverb.',
        example: 'Adjective: "quick learner" | Adverb: "learns quickly"'
      },
      {
        tag: 'Voice',
        front: 'Convert to Passive Voice: "The students solved the math problem."',
        back: '"The math problem was solved by the students."',
        example: 'Object ("the math problem") becomes the subject receiving the action.'
      },
      {
        tag: 'Speech',
        front: 'Convert to Indirect Speech: Marco said, "I will finish my reviewer tonight."',
        back: 'Marco said that he would finish his reviewer that night.',
        example: '"Will" shifts to "would", and "tonight" shifts to "that night".'
      },
      {
        tag: 'Reading Comprehension',
        front: 'What is an inference?',
        back: 'A logical conclusion reached by combining clues from the text with your own background knowledge.',
        example: 'Text: "Dark clouds gathered and thunder rumbled." Inference: It is about to rain.'
      },
      {
        tag: 'Vocabulary',
        front: 'Distinguish between homonyms and homophones.',
        back: 'Homophones sound the same but have different meanings/spellings (sea/see). Homonyms share the same spelling or pronunciation with different meanings (bat: animal vs. sports equipment).',
        example: 'Pair / Pear (homophones)'
      },
      {
        tag: 'Figurative Language',
        front: 'What does the idiom "burn the midnight oil" mean?',
        back: 'To stay up late at night studying or working hard.',
        example: 'She burned the midnight oil to prepare for her exams.'
      }
    ],
    quiz: [
      {
        topicTag: 'Verb Tenses',
        question: 'Choose the correct verb form: "Every morning before class, Carlo _____ his notes for fifteen minutes."',
        options: ['review', 'reviews', 'reviewed', 'will reviewed'],
        answer: 1,
        explanation:
          '"Every morning" signals a habitual action (Simple Present), and the singular subject "Carlo" requires the singular verb "reviews".'
      },
      {
        topicTag: 'Active & Passive Voice',
        question: 'Which sentence is written in the ACTIVE voice?',
        options: [
          'The classroom was cleaned by the Grade 7 officers.',
          'A new reading corner was built near the library.',
          'The science club planted twenty seedlings around the campus.',
          'The announcements were posted on the bulletin board.'
        ],
        answer: 2,
        explanation:
          'In "The science club planted twenty seedlings...", the subject ("The science club") directly performs the action ("planted").'
      },
      {
        topicTag: 'Direct & Indirect Speech',
        question: 'Which is the correct indirect speech for: Teacher Liza said, "Pass your papers now."',
        options: [
          'Teacher Liza told us to pass our papers then.',
          'Teacher Liza said pass your papers now.',
          'Teacher Liza told us passing our papers.',
          'Teacher Liza asked if we passed our papers.'
        ],
        answer: 0,
        explanation:
          'Imperative commands in indirect speech use "told [object] to + base verb", and "now" shifts to "then".'
      },
      {
        topicTag: 'Literary Devices',
        question: 'Identify the literary device: "The wind whispered secrets through the bamboo trees."',
        options: ['Simile', 'Hyperbole', 'Personification', 'Alliteration'],
        answer: 2,
        explanation:
          'Personification gives human qualities ("whispered secrets") to non-human things ("the wind").'
      },
      {
        topicTag: 'Vocabulary & Homophones',
        question: 'Select the correct word to complete the sentence: "The new policy will positively _____ student reading habits."',
        options: ['effect', 'affect', 'affection', 'effective'],
        answer: 1,
        explanation:
          '"Affect" is usually a verb meaning to influence or make a difference to, whereas "effect" is usually a noun meaning a result.'
      },
      {
        topicTag: 'Word Parts',
        question: 'If "bio-" means life and "-logy" means study of, what does "microbiology" mean?',
        options: [
          'The study of stars and planets',
          'The study of microscopic living organisms',
          'The history of ancient civilizations',
          'The measurement of large landforms'
        ],
        answer: 1,
        explanation:
          '"Micro-" (tiny/small) + "bio-" (life) + "-logy" (study of) = the study of microscopic living organisms.'
      }
    ]
  },
  {
    id: 'math',
    shortTitle: 'Math',
    title: 'Mathematics Reviewer',
    subtitle: 'Number Sense, Ratios, Geometry, Statistics & Algebra',
    icon: '📐',
    iconBg: 'bg-amber-100 text-amber-800',
    pillClass: 'bg-amber-50 text-amber-800 border border-amber-200',
    barClass: 'bg-amber-500',
    badgeName: 'Math Whiz',
    badgeIcon: '🧮',
    description:
      'Sharpen your skills in fractions and decimals, ratios and percentages, perimeter/area/volume, mean/median/mode, and algebraic patterns.',
    studyStrategy:
      'Always write down the given values and formula first before computing. Double-check decimal places and simplify fractions to lowest terms.',
    topics: [
      {
        id: 'math-operations',
        category: 'Number & Operations',
        title: 'Operations on Whole Numbers, Decimals & Fractions',
        summary:
          'Fluent arithmetic with whole numbers, decimals, and fractions is the backbone of all Grade 7 mathematics.',
        keyPoints: [
          {
            label: 'Order of Operations (PEMDAS / GEMDAS)',
            detail:
              'Simplify Grouping symbols first, then Exponents, Multiplication/Division (left to right), and Addition/Subtraction (left to right).'
          },
          {
            label: 'Fractions & Decimals',
            detail:
              'To add/subtract fractions, find a common denominator (LCD). To multiply fractions, multiply numerators and denominators straight across. Line up decimal points when adding/subtracting decimals.'
          }
        ],
        bridgeTip:
          'In Grade 7, fractions and decimals appear everywhere—from algebraic coefficients to probability and scientific measurements.',
        quickCheck: {
          question: 'What is 3/4 + 1/8 in simplest form?',
          options: ['4/12', '7/8', '4/8', '5/8'],
          answer: 1,
          explanation:
            'Convert 3/4 to eighths: 3/4 = 6/8. Then add 6/8 + 1/8 = 7/8.'
        }
      },
      {
        id: 'math-ratio',
        category: 'Proportional Reasoning',
        title: 'Ratio, Proportion & Percentage',
        summary:
          'Ratios compare quantities, proportions show equal ratios, and percentages express parts per hundred.',
        keyPoints: [
          {
            label: 'Ratio & Proportion',
            detail:
              'A ratio compares two quantities (e.g., 2:3). In a proportion a/b = c/d, cross-products are equal (a × d = b × c).'
          },
          {
            label: 'Percentage Formula (P = B × R)',
            detail:
              'Percentage = Base × Rate. To find 25% of 80: 80 × 0.25 = 20. To convert a decimal to percent, multiply by 100.'
          }
        ],
        bridgeTip:
          'Discounts, tax rates, test scores, and map scales in high school all use proportional reasoning.',
        quickCheck: {
          question:
            'In a class of 40 students, 85% passed the pre-test on their first try. How many students passed?',
          options: ['30', '32', '34', '36'],
          answer: 2,
          explanation: '40 × 0.85 = 34 students.'
        }
      },
      {
        id: 'math-geometry',
        category: 'Measurement & Space',
        title: 'Basic Geometry: Perimeter, Area & Volume',
        summary:
          'Measure 1D boundaries (perimeter), 2D flat surfaces (area), and 3D space inside solids (volume).',
        keyPoints: [
          {
            label: 'Perimeter & Area',
            detail:
              'Rectangle: P = 2(l + w), A = l × w. Triangle: A = ½ × b × h. Circle: C = 2πr, A = πr² (use π ≈ 3.14).'
          },
          {
            label: 'Volume of Rectangular Prisms & Cubes',
            detail:
              'Rectangular prism: V = l × w × h (measured in cubic units like cm³ or m³). Cube: V = s³.'
          }
        ],
        bridgeTip:
          'Always check the units in your final answer: cm for perimeter, cm² for area, and cm³ for volume.',
        quickCheck: {
          question:
            'A rectangular garden is 9 meters long and 5 meters wide. What is its area?',
          options: ['14 m²', '28 m²', '45 m²', '90 m²'],
          answer: 2,
          explanation: 'Area = length × width = 9 m × 5 m = 45 m².'
        }
      },
      {
        id: 'math-stats-algebra',
        category: 'Data & Patterns',
        title: 'Basic Statistics (Mean, Median, Mode) & Simple Algebra',
        summary:
          'Summarize datasets with measures of central tendency and use variables to represent unknown numbers in patterns.',
        keyPoints: [
          {
            label: 'Mean, Median & Mode',
            detail:
              'Mean = sum of all values ÷ count. Median = middle value when ordered from least to greatest. Mode = most frequently occurring value.'
          },
          {
            label: 'Simple Patterns & Algebra',
            detail:
              'Identify the rule in sequences (e.g., 3, 7, 11, 15... adds 4 each step). Solve 1-step equations by inverse operations: if x + 9 = 15, then x = 15 − 9 = 6.'
          }
        ],
        bridgeTip:
          'Grade 7 introduces full algebraic expressions and linear equations—mastering inverse operations now makes that transition smooth.',
        quickCheck: {
          question: 'Find the median of the quiz scores: 14, 18, 12, 20, 16.',
          options: ['12', '16', '18', '20'],
          answer: 1,
          explanation:
            'Order the numbers first: 12, 14, 16, 18, 20. The middle (3rd) value is 16.'
        }
      }
    ],
    flashcards: [
      {
        tag: 'Operations',
        front: 'What does PEMDAS stand for?',
        back: 'Parentheses, Exponents, Multiplication and Division (left to right), Addition and Subtraction (left to right).',
        example: '8 + 2 × 5 = 8 + 10 = 18 (not 50!)'
      },
      {
        tag: 'Percentage',
        front: 'How do you find 15% of 200?',
        back: 'Convert 15% to decimal (0.15) and multiply by 200: 0.15 × 200 = 30.',
        example: '10% of 200 is 20, plus 5% (10) = 30.'
      },
      {
        tag: 'Geometry',
        front: 'Formula for the Area of a Triangle',
        back: 'Area = ½ × base × height (A = ½bh)',
        example: 'Base = 10 cm, Height = 6 cm → A = ½(10)(6) = 30 cm²'
      },
      {
        tag: 'Geometry',
        front: 'Formula for the Volume of a Rectangular Prism',
        back: 'Volume = length × width × height (V = lwh)',
        example: '4 cm × 3 cm × 5 cm = 60 cm³'
      },
      {
        tag: 'Statistics',
        front: 'How do you find the Median when there is an even number of data values?',
        back: 'Arrange the numbers in order and take the average (mean) of the two middle numbers.',
        example: 'For 4, 6, 8, 10 → (6 + 8) ÷ 2 = 7'
      },
      {
        tag: 'Algebra',
        front: 'Solve for n: 3n − 4 = 11',
        back: 'Add 4 to both sides (3n = 15), then divide by 3: n = 5.',
        example: 'Check: 3(5) − 4 = 15 − 4 = 11'
      }
    ],
    quiz: [
      {
        topicTag: 'Order of Operations',
        question: 'Evaluate: 24 ÷ 4 + 3 × 2',
        options: ['12', '18', '4.5', '10'],
        answer: 0,
        explanation:
          'Perform division and multiplication first from left to right: (24 ÷ 4) + (3 × 2) = 6 + 6 = 12.'
      },
      {
        topicTag: 'Fractions & Decimals',
        question: 'A recipe needs 2.5 cups of flour. If you want to make half of the recipe, how much flour do you need?',
        options: ['1.5 cups', '1.25 cups', '0.75 cups', '2.0 cups'],
        answer: 1,
        explanation: 'Half of 2.5 is 2.5 ÷ 2 = 1.25 cups.'
      },
      {
        topicTag: 'Ratio & Proportion',
        question: 'The ratio of boys to girls in a study club is 3 : 4. If there are 12 boys, how many girls are there?',
        options: ['15', '16', '18', '20'],
        answer: 1,
        explanation: 'Set up a proportion: 3/4 = 12/g. Since 3 × 4 = 12, multiply 4 × 4 = 16 girls.'
      },
      {
        topicTag: 'Geometry (Volume)',
        question: 'What is the volume of a shoebox measuring 30 cm long, 15 cm wide, and 10 cm high?',
        options: ['55 cm³', '450 cm³', '4,500 cm³', '900 cm³'],
        answer: 2,
        explanation: 'V = l × w × h = 30 × 15 × 10 = 4,500 cm³.'
      },
      {
        topicTag: 'Statistics (Mean)',
        question: 'Lara scored 88, 92, 85, and 95 on her four quizzes. What is her mean (average) score?',
        options: ['88', '89', '90', '91'],
        answer: 2,
        explanation: 'Sum = 88 + 92 + 85 + 95 = 360. Divide by 4 quizzes: 360 ÷ 4 = 90.'
      },
      {
        topicTag: 'Patterns & Algebra',
        question: 'What is the next number in the pattern: 2, 5, 11, 23, ___?',
        options: ['35', '46', '47', '48'],
        answer: 2,
        explanation:
          'Each term is doubled plus 1: 2(2)+1=5, 5(2)+1=11, 11(2)+1=23, so 23(2)+1 = 47.'
      }
    ]
  },
  {
    id: 'science',
    shortTitle: 'Science',
    title: 'Science Reviewer',
    subtitle: 'Life Science, Physical Science, Earth Science & Scientific Method',
    icon: '🔬',
    iconBg: 'bg-emerald-100 text-emerald-700',
    pillClass: 'bg-emerald-50 text-emerald-700 border border-emerald-200',
    barClass: 'bg-emerald-600',
    badgeName: 'Science Explorer',
    badgeIcon: '🧬',
    description:
      'Review cells, body systems, ecosystems, matter, forces and energy, weather and geological processes, and scientific investigation.',
    studyStrategy:
      'Connect scientific terms to real-world observations around you—like boiling water (phase change), typhoon warnings (weather), or plant growth (photosynthesis).',
    topics: [
      {
        id: 'sci-life',
        category: 'Life Science',
        title: 'Cells, Body Systems, Ecosystems, Biodiversity & Genetics',
        summary:
          'Living things are organized from microscopic cells to complex organ systems and interdependent ecosystems.',
        keyPoints: [
          {
            label: 'Cell Structure & Genetics',
            detail:
              'The cell is the basic unit of life. The nucleus contains DNA (genetic material) that passes traits from parents to offspring. Plant cells have cell walls and chloroplasts; animal cells do not.'
          },
          {
            label: 'Body Systems, Ecosystems & Biodiversity',
            detail:
              'Organ systems work together (e.g., respiratory brings in O₂, circulatory delivers it). Ecosystems link biotic (living) and abiotic (non-living) factors; high biodiversity keeps ecosystems resilient.'
          }
        ],
        bridgeTip:
          'In Grade 7 Biology, you will use compound microscopes to examine plant and animal cells firsthand.',
        quickCheck: {
          question:
            'Which cell organelle is found in plant cells for photosynthesis but is absent in animal cells?',
          options: ['Nucleus', 'Cell membrane', 'Chloroplast', 'Mitochondria'],
          answer: 2,
          explanation:
            'Chloroplasts capture sunlight to produce food via photosynthesis and are found in plant cells, not animal cells.'
        }
      },
      {
        id: 'sci-physical',
        category: 'Physical Science',
        title: 'Matter, Forces & Motion, Energy & Waves',
        summary:
          'Physical science explains what things are made of and how forces, energy, and waves make them move and interact.',
        keyPoints: [
          {
            label: 'Matter & Its Properties',
            detail:
              'Matter has mass and takes up space (solid, liquid, gas). Physical changes alter form without creating a new substance (melting ice); chemical changes form new substances (rusting iron).'
          },
          {
            label: 'Forces, Motion, Energy & Waves',
            detail:
              'Forces (pushes/pulls like gravity and friction) change an object’s motion. Energy transforms (potential ↔ kinetic) and cannot be created or destroyed. Waves (sound, light) transfer energy.'
          }
        ],
        bridgeTip:
          'Understanding speed, distance, time, and energy transformations prepares you directly for Grade 7 Physics.',
        quickCheck: {
          question: 'Which of the following is an example of a CHEMICAL change?',
          options: [
            'Cutting a sheet of paper into strips',
            'Ice cubes melting in a glass of water',
            'Burning a piece of wood into ash and smoke',
            'Dissolving sugar in warm water'
          ],
          answer: 2,
          explanation:
            'Burning wood produces new substances (ash, smoke, gases) that cannot be reversed back into wood.'
        }
      },
      {
        id: 'sci-earth',
        category: 'Earth Science',
        title: 'Weather, Climate, Natural Resources & Geological Processes',
        summary:
          'Earth is a dynamic system shaped by atmospheric patterns, surface processes, and natural resources.',
        keyPoints: [
          {
            label: 'Weather vs. Climate',
            detail:
              'Weather is the short-term atmospheric condition (rainy today); Climate is the long-term average weather pattern of a region over decades.'
          },
          {
            label: 'Natural Resources & Geological Processes',
            detail:
              'Renewable resources replenish naturally (solar, wind, water); non-renewable resources are finite (coal, oil). Weathering breaks down rocks, erosion transports sediment, and plate movements cause earthquakes and volcanoes.'
          }
        ],
        bridgeTip:
          'Because the Philippines lies along the Pacific Ring of Fire and typhoon belt, Earth Science is heavily emphasized in Junior High.',
        quickCheck: {
          question:
            'What process wears away and transports soil and rock from one place to another via wind or flowing water?',
          options: ['Condensation', 'Erosion', 'Photosynthesis', 'Evaporation'],
          answer: 1,
          explanation:
            'Erosion is the movement of weathered rock and soil by natural agents like water, wind, or gravity.'
        }
      },
      {
        id: 'sci-method',
        category: 'Scientific Method',
        title: 'Hypothesis Formation, Experimentation & Data Analysis',
        summary:
          'Scientists answer questions systematically by testing hypotheses through fair, controlled experiments.',
        keyPoints: [
          {
            label: 'Hypothesis & Variables',
            detail:
              'A hypothesis is a testable prediction ("If..., then..."). Independent variable = what you change; Dependent variable = what you measure; Controlled variables = kept the same.'
          },
          {
            label: 'Experimentation & Data Analysis',
            detail:
              'Record observations in tables/graphs, look for patterns, and draw conclusions based on evidence rather than guesses.'
          }
        ],
        bridgeTip:
          'Every Grade 7 Science Investigatory Project (SIP) starts with identifying clear independent, dependent, and controlled variables.',
        quickCheck: {
          question:
            'A student tests how different amounts of sunlight affect the height of munggo (monggo) plants. What is the DEPENDENT variable?',
          options: [
            'The amount of sunlight each plant receives',
            'The height of the munggo plants',
            'The type of soil used in the pots',
            'The amount of water given daily'
          ],
          answer: 1,
          explanation:
            'The dependent variable is what is measured as the outcome—in this case, the height of the plants.'
        }
      }
    ],
    flashcards: [
      {
        tag: 'Life Science',
        front: 'What is the role of the circulatory system?',
        back: 'It transports oxygen, nutrients, and hormones to cells throughout the body and removes waste products like carbon dioxide.',
        example: 'Main organs: Heart, blood, and blood vessels.'
      },
      {
        tag: 'Physical Science',
        front: 'Compare Potential Energy and Kinetic Energy.',
        back: 'Potential energy is stored energy due to position or state; Kinetic energy is the energy of motion.',
        example: 'A book on a high shelf has potential energy; falling down, it has kinetic energy.'
      },
      {
        tag: 'Physical Science',
        front: 'What is the difference between a conductor and an insulator?',
        back: 'A conductor allows heat or electricity to pass through easily (e.g., copper, aluminum); an insulator resists the flow (e.g., rubber, wood, plastic).',
        example: 'Electrical wires use copper inside and plastic insulation outside.'
      },
      {
        tag: 'Earth Science',
        front: 'How does Weather differ from Climate?',
        back: 'Weather is day-to-day atmospheric behavior; Climate is the average weather pattern over a long period (30+ years).',
        example: 'A sudden afternoon thunderstorm is weather; the Philippines having a tropical climate is climate.'
      },
      {
        tag: 'Earth Science',
        front: 'Name two renewable and two non-renewable natural resources.',
        back: 'Renewable: Solar energy, wind energy, geothermal, water. Non-renewable: Coal, petroleum (oil), natural gas.',
        example: 'Geothermal plants in Leyte and Albay harness renewable Earth heat.'
      },
      {
        tag: 'Scientific Method',
        front: 'In a fair experiment, how many independent variables should you change at a time?',
        back: 'Only ONE independent variable, while keeping all other conditions (controlled variables) constant.',
        example: 'This ensures you know which factor caused the observed change.'
      }
    ],
    quiz: [
      {
        topicTag: 'Life Science (Ecosystems)',
        question: 'In a rice field food chain (Rice Plant → Grasshopper → Frog → Snake), what role does the grasshopper play?',
        options: ['Producer', 'Primary consumer (herbivore)', 'Secondary consumer', 'Decomposer'],
        answer: 1,
        explanation:
          'The rice plant is the producer; the grasshopper eats the plant directly, making it the primary consumer.'
      },
      {
        topicTag: 'Life Science (Body Systems)',
        question: 'Which two body systems work together most directly to deliver oxygen from inhaled air to your muscles?',
        options: [
          'Digestive and Skeletal systems',
          'Respiratory and Circulatory systems',
          'Excretory and Integumentary systems',
          'Nervous and Skeletal systems'
        ],
        answer: 1,
        explanation:
          'The respiratory system brings oxygen into the lungs, and the circulatory system transports that oxygen via blood to muscles.'
      },
      {
        topicTag: 'Physical Science (Forces)',
        question: 'Why does a rolling ball eventually slow down and stop on a flat floor even when nobody touches it?',
        options: [
          'Its mass disappears over time',
          'Friction between the ball and the floor opposes its motion',
          'Gravity pulls it sideways',
          'Air turns into a solid wall'
        ],
        answer: 1,
        explanation:
          'Friction is a contact force that opposes motion between two surfaces, gradually slowing the rolling ball.'
      },
      {
        topicTag: 'Physical Science (Waves)',
        question: 'Why do you see lightning flash BEFORE you hear the clap of thunder during a storm?',
        options: [
          'Lightning happens earlier than thunder',
          'Light travels much faster than sound',
          'Sound cannot travel through air',
          'Eyes react faster than ears'
        ],
        answer: 1,
        explanation:
          'Light waves travel at ~300,000 km/s, whereas sound waves travel at ~343 m/s in air.'
      },
      {
        topicTag: 'Earth Science (Water Cycle)',
        question: 'During which stage of the water cycle does water vapor cool down in the atmosphere to form clouds?',
        options: ['Evaporation', 'Condensation', 'Precipitation', 'Collection'],
        answer: 1,
        explanation:
          'Condensation occurs when rising water vapor cools and changes back into tiny liquid water droplets forming clouds.'
      },
      {
        topicTag: 'Scientific Method',
        question: 'If your experimental results do NOT support your hypothesis, what should a good scientist do next?',
        options: [
          'Change the data so it matches the hypothesis',
          'Ignore the experiment and copy someone else’s',
          'Analyze why it happened, revise the hypothesis, and re-test',
          'Stop doing science permanently'
        ],
        answer: 2,
        explanation:
          'Disproving a hypothesis still provides valuable evidence; scientists analyze the data, refine their hypothesis, and test again.'
      }
    ]
  },
  {
    id: 'filipino',
    shortTitle: 'Filipino',
    title: 'Filipino Reviewer',
    subtitle: 'Gramatika, Bahagi ng Pananalita at Kayarian ng Pangungusap',
    icon: 'PH',
    isPhFlag: true,
    iconBg: 'bg-rose-100 text-rose-700',
    pillClass: 'bg-rose-50 text-rose-700 border border-rose-200',
    barClass: 'bg-rose-600',
    badgeName: 'Dalubhasa sa Wika',
    badgeIcon: '🏅',
    description:
      'Unawain nang malalim ang mga bahagi ng pananalita (pangngalan, panghalip, pandiwa, pang-uri, pang-abay) at ang apat na kayarian ng pangungusap.',
    studyStrategy:
      'Magbasa ng mga balita, maikling kuwento, at sanaysay sa Filipino araw-araw. Tukuyin ang simuno at panaguri sa bawat pangungusap upang masanay sa pagsusuri ng estruktura ng wika.',
    topics: [
      {
        id: 'fil-pangngalan-panghalip',
        category: 'Gramatika at Estruktura ng Wika',
        title: 'Bahagi ng Pananalita: Pangngalan at Panghalip',
        summary:
          'Ang pangngalan at panghalip ang nagsisilbing paksa o tagaganap sa loob ng pangungusap.',
        keyPoints: [
          {
            label: 'Pangngalan (Noun)',
            detail:
              'Ngalan ng tao, bagay, hayop, pook, o pangyayari. Pantangi = tiyak na ngalan at nagsisimula sa malaking titik (Ateneo, Jose Rizal, Maynila); Pambalana = karaniwang ngalan (paaralan, bayani, lungsod).'
          },
          {
            label: 'Panghalip (Pronoun)',
            detail:
              'Salitang panghalili o pamalit sa pangngalan upang maiwasan ang pag-uulit. Halimbawa: Panao (ako, ikaw, siya, kami, tayo, sila) at Pamatlig (ito, iyan, iyon, dito, doon).'
          }
        ],
        bridgeTip:
          'Sa pagsulat ng sanaysay sa Grade 7 Filipino, nakatutulong ang wastong paggamit ng panghalip upang maging malinaw at hindi paulit-ulit ang iyong mga talata.',
        quickCheck: {
          question:
            'Alin sa sumusunod ang pangngalang PANTANGI?',
          options: ['lungsod', 'mag-aaral', 'Lungsod Quezon', 'aklat'],
          answer: 2,
          explanation:
            'Ang "Lungsod Quezon" ay tiyak na ngalan ng isang pook kaya ito ay pangngalang pantangi.'
        }
      },
      {
        id: 'fil-pandiwa',
        category: 'Gramatika at Estruktura ng Wika',
        title: 'Bahagi ng Pananalita: Pandiwa at Aspekto Nito',
        summary:
          'Ang pandiwa ay salitang nagsasaad ng kilos o galaw at nagbabago ayon sa aspekto kung kailan ito naganap.',
        keyPoints: [
          {
            label: 'Kahulugan ng Pandiwa (Verb)',
            detail:
              'Nagbibigay-buhay sa pangungusap sa pamamagitan ng pagpapakita ng kilos (nag-aral, sumulat, tumakbo, nagbabasa).'
          },
          {
            label: 'Tatlong Pangunahing Aspekto ng Pandiwa',
            detail:
              'Perpektibo / Naganap na ("nagbasa"); Imperpektibo / Nagaganap pa ("nagbabasa"); Kontemplatibo / Magaganap pa lamang ("magbabasa").'
          }
        ],
        bridgeTip:
          'Madalas itanong sa pagsusulit ang pagtukoy sa tamang aspekto ng pandiwa batay sa mga pahiwatig na oras tulad ng "kahapon", "kasalukuyan", at "bukas".',
        quickCheck: {
          question:
            'Piliin ang tamang pandiwa: "_____ nang mabuti si Marco kagabi para sa kanyang pagsusulit."',
          options: ['Mag-aaral', 'Nag-aaral', 'Nag-aral', 'Mag-aral'],
          answer: 2,
          explanation:
            'Ang salitang "kagabi" ay nagpapakita na tapos na ang kilos, kaya perpektibo ("Nag-aral") ang wasto.'
        }
      },
      {
        id: 'fil-panguri-pangabay',
        category: 'Gramatika at Estruktura ng Wika',
        title: 'Bahagi ng Pananalita: Pang-uri at Pang-abay',
        summary:
          'Parehong naglalarawan ang pang-uri at pang-abay, ngunit magkaiba ang bahagi ng pananalitang kanilang binibigyang-turing.',
        keyPoints: [
          {
            label: 'Pang-uri (Adjective)',
            detail:
              'Naglalarawan o nagbibigay-turing sa pangngalan o panghalip. Halimbawa: "Masipag na bata si Leni." (Inilalarawan ang pangngalang "bata").'
          },
          {
            label: 'Pang-abay (Adverb)',
            detail:
              'Nagbibigay-turing sa pandiwa, pang-uri, o kapwa pang-abay. Halimbawa: "Masipag na nag-aaral si Leni." (Inilalarawan ang pandiwang "nag-aaral").'
          }
        ],
        bridgeTip:
          'Tandaan: Kung ang tinutukoy ng salitang naglalarawan ay BAGAY/TAO → Pang-uri. Kung KILOS → Pang-abay.',
        quickCheck: {
          question:
            'Ano ang gamit ng salitang may salungguhit sa pangungusap: "[Mabilis] na tumakbo ang atleta patungo sa finish line."',
          options: ['Pangngalan', 'Panghalip', 'Pang-uri', 'Pang-abay'],
          answer: 3,
          explanation:
            'Inilalarawan ng "mabilis" kung paano isinagawa ang pandiwang "tumakbo", kaya ito ay isang pang-abay.'
        }
      },
      {
        id: 'fil-kayarian',
        category: 'Gramatika at Estruktura ng Wika',
        title: 'Kayarian ng Pangungusap (Payak, Tambalan, Hugnayan, Langkapan)',
        summary:
          'Mauuri ang pangungusap ayon sa bilang ng sugnay na makapag-iisa at sugnay na di-makapag-iisa.',
        keyPoints: [
          {
            label: 'Payak at Tambalan',
            detail:
              'Payak: Isang buong diwa lamang ("Nagbabasa si Ana."). Tambalan: Dalawa o higit pang sugnay na makapag-iisa na pinag-uugnay ng at, ngunit, o, subalit ("Nagbabasa si Ana at nagsusulat si Ben.").'
          },
          {
            label: 'Hugnayan at Langkapan',
            detail:
              'Hugnayan: Isang sugnay na makapag-iisa + isa o higit pang di-makapag-iisa gamit ang dahil, kung, kapag, upang ("Papasa tayo kung mag-aaral tayo nang mabuti."). Langkapan: Dalawang makapag-iisa + isa o higit pang di-makapag-iisa.'
          }
        ],
        bridgeTip:
          'Sa pagsusuri ng kayarian, hanapin muna ang mga pangatnig (conjunctions) tulad ng "at/ngunit" (tambalan) at "dahil/kung/upang" (hugnayan).',
        quickCheck: {
          question:
            'Anong kayarian ng pangungusap ito: "Magtatagumpay ang mag-aaral kung magsisikap siya sa pag-aaral."',
          options: ['Payak', 'Tambalan', 'Hugnayan', 'Langkapan'],
          answer: 2,
          explanation:
            'Binubuo ito ng isang sugnay na makapag-iisa ("Magtatagumpay ang mag-aaral") at isang sugnay na di-makapag-iisa ("kung magsisikap siya sa pag-aaral"), kaya ito ay Hugnayan.'
        }
      }
    ],
    flashcards: [
      {
        tag: 'Bahagi ng Pananalita',
        front: 'Ano ang pagkakaiba ng Pangngalang Pantangi at Pambalana?',
        back: 'Ang Pantangi ay tiyak na ngalan at nagsisimula sa malaking titik (hal. Pilipinas); ang Pambalana ay karaniwang ngalan (hal. bansa).',
        example: 'Guro (Pambalana) vs. Bb. Santos (Pantangi)'
      },
      {
        tag: 'Bahagi ng Pananalita',
        front: 'Ano ang Panghalip?',
        back: 'Salitang inihahalili o ipinapalit sa pangngalan upang hindi maging paulit-ulit ang pangungusap.',
        example: 'ako, ikaw, siya, kami, tayo, sila, ito, iyan'
      },
      {
        tag: 'Pandiwa',
        front: 'Ibigay ang tatlong aspekto ng pandiwang "sulat".',
        back: 'Perpektibo: sumulat | Imperpektibo: sumusulat | Kontemplatibo: susulat',
        example: 'Naganap, Nagaganap, Magaganap'
      },
      {
        tag: 'Pang-uri vs. Pang-abay',
        front: 'Paano malalaman kung Pang-uri o Pang-abay ang isang salitang naglalarawan?',
        back: 'Pang-uri kung naglalarawan sa pangngalan/panghalip; Pang-abay kung naglalarawan sa pandiwa, pang-uri, o kapwa pang-abay.',
        example: '"Magandang awit" (Pang-uri) vs. "Magandang umawit" (Pang-abay)'
      },
      {
        tag: 'Kayarian ng Pangungusap',
        front: 'Ano ang Tambalang Pangungusap?',
        back: 'Pangungusap na binubuo ng dalawa o higit pang sugnay na makapag-iisa na pinag-uugnay ng pangatnig na panimbang (at, ngunit, o, subalit).',
        example: 'Nagluto si Nanay at naglinis naman si Tatay.'
      },
      {
        tag: 'Kayarian ng Pangungusap',
        front: 'Ano ang Hugnayang Pangungusap?',
        back: 'Binubuo ng isang sugnay na makapag-iisa at isa o higit pang sugnay na di-makapag-iisa (gamit ang dahil, kung, nang, upang, kapag).',
        example: 'Natuwa ang guro dahil mataas ang marka ng klase.'
      }
    ],
    quiz: [
      {
        topicTag: 'Panghalip',
        question: 'Piliin ang angkop na panghalip: "Sina Miguel at Paolo ay magkaklase. _____ ay sabay na nagre-review sa silid-aklatan."',
        options: ['Siya', 'Kami', 'Sila', 'Ikaw'],
        answer: 2,
        explanation:
          'Ang "Sina Miguel at Paolo" ay maramihang ikatlong panauhan, kaya "Sila" ang wastong panghalip na panao.'
      },
      {
        topicTag: 'Pandiwa',
        question: 'Alin sa mga salita ang nasa aspektong KONTEMPLATIBO (magaganap pa lamang)?',
        options: ['naglakad', 'naglalakad', 'maglalakad', 'kalalakad'],
        answer: 2,
        explanation:
          'Ang "maglalakad" ay nagpapakita ng kilos na hindi pa nasisimulan at gagawin pa lamang.'
      },
      {
        topicTag: 'Pang-uri at Pang-abay',
        question: 'Sa pangungusap na "Maingat na inilagay ni Liza ang babasaging baso sa mesa," aling salita ang PANG-URI?',
        options: ['Maingat', 'inilagay', 'babasaging', 'mesa'],
        answer: 2,
        explanation:
          'Ang "babasaging" ay naglalarawan sa pangngalang "baso" (pang-uri), samantalang ang "maingat" ay naglalarawan sa pandiwang "inilagay" (pang-abay).'
      },
      {
        topicTag: 'Kayarian ng Pangungusap',
        question: 'Tukuyin ang kayarian: "Ang mga mag-aaral sa ikapitong baitang ay masisipag at magagalang."',
        options: ['Payak', 'Tambalan', 'Hugnayan', 'Langkapan'],
        answer: 0,
        explanation:
          'Bagama’t may dalawang pang-uri ("masisipag at magagalang"), mayroon lamang itong iisang buong diwa (payak na simuno at tambalang panaguri), kaya ito ay Payak na pangungusap.'
      },
      {
        topicTag: 'Kayarian ng Pangungusap',
        question: 'Anong kayarian ng pangungusap ang: "Umuwi nang maaga si Carlo ngunit naiwan pa sa paaralan si Marco."',
        options: ['Payak', 'Tambalan', 'Hugnayan', 'Langkapan'],
        answer: 1,
        explanation:
          'Dalawang sugnay na makapag-iisa ang pinag-ugnay ng pangatnig na "ngunit", kaya ito ay Tambalan.'
      },
      {
        topicTag: 'Kayarian ng Pangungusap',
        question: 'Alin sa sumusunod ang LANGKAPANG pangungusap?',
        options: [
          'Nag-aral nang mabuti si Rosa.',
          'Nag-aral si Rosa at nagpahinga si Dina.',
          'Nag-aral si Rosa upang makapasa siya.',
          'Nag-aral si Rosa at nagbasa si Dina upang makapasa sila sa pagsusulit.'
        ],
        answer: 3,
        explanation:
          'Mayroon itong dalawang sugnay na makapag-iisa ("Nag-aral si Rosa" at "nagbasa si Dina") at isang sugnay na di-makapag-iisa ("upang makapasa sila sa pagsusulit").'
      }
    ]
  }
]

const jumpstartWeeks = [
  {
    week: 'Week 1',
    focus: 'Literacy & Wika Foundations (English & Filipino)',
    activities: [
      'Days 1–2: Parts of speech, bahagi ng pananalita, and sentence structure diagnostics.',
      'Days 3–4: Active/passive voice, verb tenses, and kayarian ng pangungusap.',
      'Day 5: Short passage reading comprehension & paragraph summarizing drill.'
    ]
  },
  {
    week: 'Week 2',
    focus: 'Core Numeracy & Proportional Thinking (Math)',
    activities: [
      'Days 1–2: Whole numbers, fractions, decimals, and GEMDAS mastery.',
      'Days 3–4: Ratios, proportions, percentages, and real-world word problems.',
      'Day 5: Timed 15-minute numeracy speed & accuracy challenge.'
    ]
  },
  {
    week: 'Week 3',
    focus: 'Scientific Inquiry & Natural Systems (Science)',
    activities: [
      'Days 1–2: Cell structure, body systems, biodiversity, and ecosystems.',
      'Days 3–4: Matter, forces, energy, waves, and Philippine weather/geology.',
      'Day 5: Scientific Method lab scenario (identifying variables & hypotheses).'
    ]
  },
  {
    week: 'Week 4',
    focus: 'Geometry, Data & Full Grade 7 Readiness Synthesis',
    activities: [
      'Days 1–2: Perimeter, area, volume, mean/median/mode, and algebraic patterns.',
      'Days 3–4: Mixed cross-subject practice & flashcard rapid recall.',
      'Day 5: Goal-setting reflection & transition orientation for Grade 7 subjects.'
    ]
  }
]

const readinessChecklist = [
  {
    id: 'chk-read',
    title: 'Daily 15-Minute Reading Habit',
    desc: 'Read a news article, short story, or essay in English or Filipino and summarize its main idea.'
  },
  {
    id: 'chk-english',
    title: 'Complete English Reviewer & Quiz',
    desc: 'Master all 4 English topics and score at least 4/6 on the practice quiz.'
  },
  {
    id: 'chk-math',
    title: 'Complete Math Reviewer & Quiz',
    desc: 'Master all 4 Math topics and practice solving ratio, geometry, and statistics items.'
  },
  {
    id: 'chk-science',
    title: 'Complete Science Reviewer & Quiz',
    desc: 'Master all 4 Science modules including the Scientific Method.'
  },
  {
    id: 'chk-filipino',
    title: 'Complete Filipino Reviewer & Quiz',
    desc: 'Master Bahagi ng Pananalita at Kayarian ng Pangungusap.'
  },
  {
    id: 'chk-mixed',
    title: 'Pass a Quick Mixed Challenge',
    desc: 'Test your cross-subject retention using the mixed diagnostic quiz.'
  }
]

// Computed Helpers
const currentSubject = computed(() =>
  subjects.find((s) => s.id === currentSubjectId.value)
)

const totalTopicsCount = computed(() =>
  subjects.reduce((acc, s) => acc + s.topics.length, 0)
)

const totalMasteredTopics = computed(() =>
  Object.values(state.masteredTopics).filter(Boolean).length
)

const overallMasteryPercent = computed(() =>
  totalTopicsCount.value === 0
    ? 0
    : Math.round((totalMasteredTopics.value / totalTopicsCount.value) * 100)
)

const unlockedBadgesCount = computed(
  () => subjects.filter((s) => isBadgeUnlocked(s.id)).length
)

const completedChecklistCount = computed(
  () => Object.values(state.checklist).filter(Boolean).length
)

const currentFlashcard = computed(() => {
  if (!activeDeck.value.length) {
    return { tag: '', front: '', back: '', example: '' }
  }
  return activeDeck.value[currentCardIndex.value]
})

const currentQuizQuestion = computed(() => {
  return activeQuizQuestions.value[quizIndex.value] || {}
})

function getMasteredTopicCount(subjId) {
  const subj = subjects.find((s) => s.id === subjId)
  if (!subj) return 0
  return subj.topics.filter((t) => state.masteredTopics[t.id]).length
}

function getSubjectMastery(subjId) {
  const subj = subjects.find((s) => s.id === subjId)
  if (!subj || !subj.topics.length) return 0
  return Math.round((getMasteredTopicCount(subjId) / subj.topics.length) * 100)
}

function isBadgeUnlocked(subjId) {
  const subj = subjects.find((s) => s.id === subjId)
  if (!subj) return false
  const allTopicsDone = getMasteredTopicCount(subjId) === subj.topics.length
  const quizPassed = (state.quizHighScores[subjId] || 0) >= 4
  return allTopicsDone && quizPassed
}

// Navigation & Actions
function goHome() {
  activeView.value = 'dashboard'
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function openSubject(subjId, mode = 'guide') {
  currentSubjectId.value = subjId
  activeView.value = 'subject'
  switchMode(mode)
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function switchMode(mode) {
  activeMode.value = mode
  if (mode === 'guide' && currentSubject.value) {
    const firstTopic = currentSubject.value.topics[0]
    if (firstTopic) expandedTopics[firstTopic.id] = true
  } else if (mode === 'flashcards' && currentSubject.value) {
    activeDeck.value = [...currentSubject.value.flashcards]
    currentCardIndex.value = 0
    isCardFlipped.value = false
    cardStats.gotIt = 0
    cardStats.review = 0
  } else if (mode === 'quiz' && currentSubject.value) {
    activeQuizQuestions.value = [...currentSubject.value.quiz]
    resetQuizState()
  }
}

function toggleTopicExpand(topicId) {
  expandedTopics[topicId] = !expandedTopics[topicId]
}

function answerQuickCheck(topic, optionIndex) {
  if (quickCheckAnswers[topic.id] !== undefined) return
  quickCheckAnswers[topic.id] = optionIndex
  if (optionIndex === topic.quickCheck.answer) {
    state.xp += 15
  }
}

function toggleMasteredTopic(topicId) {
  if (state.masteredTopics[topicId]) {
    delete state.masteredTopics[topicId]
  } else {
    state.masteredTopics[topicId] = true
    state.xp += 25
  }
}

// Flashcards Actions
function shuffleDeck() {
  const arr = [...activeDeck.value]
  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[arr[i], arr[j]] = [arr[j], arr[i]]
  }
  activeDeck.value = arr
  currentCardIndex.value = 0
  isCardFlipped.value = false
}

function nextCard() {
  isCardFlipped.value = false
  currentCardIndex.value = (currentCardIndex.value + 1) % activeDeck.value.length
}

function prevCard() {
  isCardFlipped.value = false
  currentCardIndex.value =
    (currentCardIndex.value - 1 + activeDeck.value.length) % activeDeck.value.length
}

function markCard(status) {
  if (status === 'gotIt') {
    cardStats.gotIt++
    state.xp += 10
  } else {
    cardStats.review++
  }
  nextCard()
}

// Quiz Actions
function resetQuizState() {
  quizIndex.value = 0
  quizSelectedOption.value = null
  quizScore.value = 0
  quizCompleted.value = false
  quizHistory.value = []
}

function selectQuizOption(optionIdx) {
  if (quizSelectedOption.value !== null) return
  quizSelectedOption.value = optionIdx
  const q = currentQuizQuestion.value
  const isCorrect = optionIdx === q.answer
  if (isCorrect) {
    quizScore.value++
    state.xp += 20
  }
  quizHistory.value.push({
    ...q,
    chosen: optionIdx,
    isCorrect
  })
}

function nextQuizQuestion() {
  if (quizIndex.value + 1 < activeQuizQuestions.value.length) {
    quizIndex.value++
    quizSelectedOption.value = null
  } else {
    quizCompleted.value = true
    if (activeView.value === 'subject' && currentSubject.value) {
      const prevBest = state.quizHighScores[currentSubject.value.id] || 0
      if (quizScore.value > prevBest) {
        state.quizHighScores[currentSubject.value.id] = quizScore.value
      }
    }
  }
}

function restartQuiz() {
  resetQuizState()
}

function startMixedChallenge() {
  const pool = []
  subjects.forEach((subj) => {
    subj.quiz.forEach((q) => {
      pool.push({
        ...q,
        subjectName: subj.shortTitle
      })
    })
  })
  for (let i = pool.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[pool[i], pool[j]] = [pool[j], pool[i]]
  }
  activeQuizQuestions.value = pool.slice(0, 8)
  resetQuizState()
  activeView.value = 'mixed'
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

// Checklist Actions
function toggleChecklistItem(id) {
  if (state.checklist[id]) {
    delete state.checklist[id]
  } else {
    state.checklist[id] = true
    state.xp += 15
  }
}

// Persistence
onMounted(() => {
  try {
    const saved = localStorage.getItem(STORAGE_KEY)
    if (saved) {
      const parsed = JSON.parse(saved)
      state.xp = parsed.xp || 0
      Object.assign(state.masteredTopics, parsed.masteredTopics || {})
      Object.assign(state.quizHighScores, parsed.quizHighScores || {})
      Object.assign(state.checklist, parsed.checklist || {})
    }
  } catch (e) {
    // Ignore storage read issues
  }
})

watch(
  state,
  (newVal) => {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(newVal))
    } catch (e) {
      // Ignore storage write issues
    }
  },
  { deep: true }
)

function resetProgress() {
  if (!confirm('Reset all mastered topics, quiz scores, and XP?')) return
  state.xp = 0
  Object.keys(state.masteredTopics).forEach((k) => delete state.masteredTopics[k])
  Object.keys(state.quizHighScores).forEach((k) => delete state.quizHighScores[k])
  Object.keys(state.checklist).forEach((k) => delete state.checklist[k])
  localStorage.removeItem(STORAGE_KEY)
}
</script>

<style>
.flip-card {
  perspective: 1000px;
  display: grid;
}

.flip-card-inner {
  grid-area: 1 / 1;
  display: grid;
  width: 100%;
  transition: transform 0.55s cubic-bezier(0.4, 0.2, 0.2, 1);
  transform-style: preserve-3d;
}

.flip-card-inner.is-flipped {
  transform: rotateY(180deg);
}

.flip-card-face {
  grid-area: 1 / 1;
  width: 100%;
  -webkit-backface-visibility: hidden;
  backface-visibility: hidden;
}

.flip-card-back {
  transform: rotateY(180deg);
}
</style>