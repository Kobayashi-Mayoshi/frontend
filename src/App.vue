<template>
  <!--
    template 是Vue组件的HTML模板部分
    所有页面显示的内容都写在这里
    就像普通HTML一样，但可以用Vue的特殊语法
  -->

  <!-- 最外层容器，整个简历页面的根元素 -->
  <div class="resume-page">

    <!-- ========== 顶部导航栏 ========== -->
    <nav class="navbar">
      <span class="nav-logo">{{ info.name }}</span>
      <div class="nav-links">
        <a href="#about">关于</a>
        <a href="#skills">技能</a>
        <a href="#experience">工作经历</a>
        <a href="#contact">联系方式</a>
      </div>
    </nav>

    <!-- ========== Hero区域：姓名+头衔+简介 ========== -->
    <section class="hero" id="about">
      <!--
        {{ }} 是Vue的插值语法，双花括号
        里面写变量名，Vue会自动把变量的值显示出来
        比如 info.name = "Your Name"，页面就显示 "Your Name"
      -->
      <h1 class="hero-name">{{ info.name }}</h1>
      <h2 class="hero-title">{{ info.title }}</h2>
      <p class="hero-summary">{{ info.summary }}</p>
      <div class="hero-meta">
        <span>📍 {{ info.location }}</span>
        <span>✉️ {{ info.email }}</span>
        <a :href="info.github" target="_blank" class="github-link">🐙 {{ info.github }}</a>
      </div>
    </section>

    <!-- ========== 技能区域 ========== -->
    <section class="section" id="skills">
      <h2 class="section-title">技能</h2>
      <div class="skills-grid">

        <!-- 后端技能 -->
        <div class="skill-card">
          <h3>后端</h3>
          <!--
            v-for 是Vue的循环指令
            意思是：对 skills.backend 数组里的每一个元素
            都生成一个 <span> 标签
            skill 是每次循环的当前元素
            :key 是Vue要求的唯一标识，用来提高渲染性能
          -->
          <div class="skill-tags">
            <span
              v-for="skill in skills.backend"
              :key="skill"
              class="tag"
            >{{ skill }}</span>
          </div>
        </div>

        <!-- 前端技能 -->
        <div class="skill-card">
          <h3>前端</h3>
          <div class="skill-tags">
            <span
              v-for="skill in skills.frontend"
              :key="skill"
              class="tag"
            >{{ skill }}</span>
          </div>
        </div>

        <!-- 其他技能 -->
        <div class="skill-card">
          <h3>其他</h3>
          <div class="skill-tags">
            <span
              v-for="skill in skills.other"
              :key="skill"
              class="tag"
            >{{ skill }}</span>
          </div>
        </div>

      </div>
    </section>

    <!-- ========== 工作经历区域 ========== -->
    <section class="section" id="experience">
      <h2 class="section-title">工作经历</h2>
      <div class="timeline">
        <!--
          这里也用 v-for 循环
          experience 是数组，每个 exp 是一段工作经历
          index 是当前循环的索引（0,1,2...）
        -->
        <div
          v-for="(exp, index) in experience"
          :key="index"
          class="timeline-item"
        >
          <div class="timeline-dot"></div>
          <div class="timeline-content">
            <h3 class="exp-company">{{ exp.company }}</h3>
            <h4 class="exp-position">{{ exp.position }}</h4>
            <span class="exp-period">{{ exp.period }}</span>
            <p class="exp-description">{{ exp.description }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ========== 联系方式区域 ========== -->
    <section class="section" id="contact">
      <h2 class="section-title">联系方式</h2>
      <div class="contact-box">
        <p>📧 {{ info.email }}</p>
        <p>🐙 {{ info.github }}</p>
        <p>📍 {{ info.location }}</p>
      </div>
    </section>

    <!-- ========== 页脚 ========== -->
    <footer class="footer">
      <p>© 2026 {{ info.name }} · Built with Vue3 + SpringBoot</p>
    </footer>

  </div>
</template>

<script>
/*
  script 是Vue组件的逻辑部分
  所有的数据、方法、生命周期钩子都写在这里
  就像Java的类体，template是视图，script是控制器
*/

// 从axios库中导入axios，用来发HTTP请求
import axios from 'axios'

export default {
  // name：这个组件的名字
  name: 'App',

  /*
    data() 函数：定义这个组件的所有数据（变量）
    必须是一个函数，返回一个对象
    这里定义的变量可以在 template 里用 {{ }} 显示
  */
  data() {
    return {
      // 个人信息，初始为空对象，等后端数据回来再填充
      info: {},
      // 技能数据，初始为空对象
      skills: {
        backend: [],
        frontend: [],
        other: []
      },
      // 工作经历，初始为空数组
      experience: []
    }
  },

  /*
    mounted()：Vue生命周期钩子
    什么是生命周期？Vue组件从创建到销毁有几个阶段：
    created（创建） → mounted（挂载到页面） → updated（更新） → unmounted（销毁）

    mounted 表示：组件已经渲染到页面上了，这时候去请求后端数据最合适
    相当于Java的构造函数初始化完成后的第一个方法
  */
  mounted() {
    // 组件挂载完成后，立即调用这三个方法获取数据
    this.fetchInfo()
    this.fetchSkills()
    this.fetchExperience()
  },

  /*
    methods：定义这个组件的所有方法
    相当于Java类里的方法
  */
  methods: {

    /*
      fetchInfo()：获取个人基本信息
      async/await 是JavaScript的异步语法
      因为网络请求需要时间，用异步可以不阻塞页面
      相当于Java的CompletableFuture，但写法更简洁
    */
    async fetchInfo() {
      try {
        // axios.get() 发送GET请求到后端接口
        // await 表示：等待请求完成，拿到结果再继续
        const response = await axios.get('https://backend-production-2697.up.railway.app/api/resume/info')

        // response.data 就是后端返回的JSON数据
        // 赋值给 this.info，Vue会自动更新页面显示
        this.info = response.data

      } catch (error) {
        // 如果请求失败（比如后端没启动），在控制台打印错误
        console.error('获取个人信息失败:', error)
      }
    },

    // 获取技能数据
    async fetchSkills() {
      try {
        const response = await axios.get('https://backend-production-2697.up.railway.app/api/resume/skills')
        this.skills = response.data
      } catch (error) {
        console.error('获取技能数据失败:', error)
      }
    },

    // 获取工作经历数据
    async fetchExperience() {
      try {
        const response = await axios.get('https://backend-production-2697.up.railway.app/api/resume/experience')
        this.experience = response.data
      } catch (error) {
        console.error('获取工作经历失败:', error)
      }
    }

  }
}
</script>

<style>
/*
  style 是Vue组件的CSS样式部分
  控制页面的外观：颜色、字体、布局等
  这里用的是深色现代风格
*/

/* ===== 全局重置和基础样式 ===== */
* {
  /* box-sizing：让宽高计算包含padding和border，更直观 */
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  /* 整体背景色：深蓝黑色 */
  background-color: #0a0e1a;
  /* 文字颜色：浅灰白 */
  color: #e2e8f0;
  /* 字体：优先用系统字体，显示更清晰 */
  font-family: 'Segoe UI', system-ui, sans-serif;
  line-height: 1.6;
}

/* ===== 导航栏 ===== */
.navbar {
  position: fixed;          /* 固定在顶部，滚动时不动 */
  top: 0;
  width: 100%;
  display: flex;            /* flex布局：让子元素横向排列 */
  justify-content: space-between; /* 两端对齐 */
  align-items: center;      /* 垂直居中 */
  padding: 1rem 3rem;
  background: rgba(10, 14, 26, 0.95); /* 半透明深色背景 */
  backdrop-filter: blur(10px);        /* 毛玻璃效果 */
  border-bottom: 1px solid #1e3a5f;
  z-index: 1000;            /* 确保导航栏在最上层 */
}

.nav-logo {
  font-size: 1.2rem;
  font-weight: 700;
  color: #38bdf8; /* 青色高亮 */
}

.nav-links a {
  color: #94a3b8;
  text-decoration: none;    /* 去掉下划线 */
  margin-left: 2rem;
  transition: color 0.3s;   /* 颜色变化动画，0.3秒过渡 */
}

.nav-links a:hover {
  color: #38bdf8; /* 鼠标悬停时变青色 */
}

/* ===== Hero区域 ===== */
.hero {
  min-height: 100vh;        /* 至少占满整个屏幕高度 */
  display: flex;
  flex-direction: column;   /* 子元素垂直排列 */
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 6rem 2rem 4rem;
  /* 渐变背景：从深蓝到更深的蓝黑 */
  background: linear-gradient(135deg, #0a0e1a 0%, #0d1b35 50%, #0a0e1a 100%);
}

.hero-name {
  font-size: 3.5rem;
  font-weight: 800;
  /* 文字渐变色效果 */
  background: linear-gradient(135deg, #38bdf8, #818cf8);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-bottom: 0.5rem;
}

.hero-title {
  font-size: 1.4rem;
  color: #38bdf8;
  margin-bottom: 1.5rem;
  font-weight: 400;
}

.hero-summary {
  max-width: 600px;
  color: #94a3b8;
  font-size: 1.05rem;
  margin-bottom: 2rem;
}

.hero-meta {
  display: flex;
  gap: 2rem;                /* 子元素之间的间距 */
  flex-wrap: wrap;          /* 屏幕小时自动换行 */
  justify-content: center;
  color: #64748b;
  font-size: 0.95rem;
}

/* ===== 通用section样式 ===== */
.section {
  max-width: 900px;
  margin: 0 auto;           /* 水平居中 */
  padding: 5rem 2rem;
}

.section-title {
  font-size: 2rem;
  font-weight: 700;
  color: #38bdf8;
  margin-bottom: 2.5rem;
  padding-bottom: 0.5rem;
  border-bottom: 2px solid #1e3a5f; /* 标题下方的蓝色分割线 */
}

/* ===== 技能卡片 ===== */
.skills-grid {
  display: grid;
  /* 自动分列：每列最小200px，最大1fr（平均分配） */
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
}

.skill-card {
  background: #0d1b35;
  border: 1px solid #1e3a5f;
  border-radius: 12px;
  padding: 1.5rem;
  transition: transform 0.3s, border-color 0.3s;
}

.skill-card:hover {
  transform: translateY(-4px); /* 鼠标悬停时向上移动4px */
  border-color: #38bdf8;
}

.skill-card h3 {
  color: #e2e8f0;
  margin-bottom: 1rem;
  font-size: 1rem;
  text-transform: uppercase; /* 全大写 */
  letter-spacing: 0.1em;
}

.skill-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tag {
  background: #1e3a5f;
  color: #38bdf8;
  padding: 0.3rem 0.8rem;
  border-radius: 20px;      /* 圆角胶囊形状 */
  font-size: 0.85rem;
  border: 1px solid #2d5a8e;
}

/* ===== 时间轴（工作经历）===== */
.timeline {
  position: relative;
  padding-left: 2rem;
}

.timeline::before {
  /* 时间轴的竖线 */
  content: '';
  position: absolute;
  left: 8px;
  top: 0;
  bottom: 0;
  width: 2px;
  background: linear-gradient(to bottom, #38bdf8, #1e3a5f);
}

.timeline-item {
  position: relative;
  margin-bottom: 2.5rem;
}

.timeline-dot {
  /* 时间轴上的圆点 */
  position: absolute;
  left: -1.6rem;
  top: 6px;
  width: 12px;
  height: 12px;
  border-radius: 50%;       /* 完全圆形 */
  background: #38bdf8;
  border: 2px solid #0a0e1a;
}

.timeline-content {
  background: #0d1b35;
  border: 1px solid #1e3a5f;
  border-radius: 12px;
  padding: 1.5rem;
  transition: border-color 0.3s;
}

.timeline-content:hover {
  border-color: #38bdf8;
}

.exp-company {
  font-size: 1.1rem;
  color: #e2e8f0;
  margin-bottom: 0.3rem;
}

.exp-position {
  color: #38bdf8;
  font-weight: 400;
  margin-bottom: 0.3rem;
}

.exp-period {
  color: #64748b;
  font-size: 0.85rem;
  display: block;
  margin-bottom: 0.8rem;
}

.exp-description {
  color: #94a3b8;
  font-size: 0.95rem;
}

/* ===== 联系方式 ===== */
.contact-box {
  background: #0d1b35;
  border: 1px solid #1e3a5f;
  border-radius: 12px;
  padding: 2rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  max-width: 400px;
}

.contact-box p {
  color: #94a3b8;
  font-size: 1rem;
}

/* ===== 页脚 ===== */
.footer {
  text-align: center;
  padding: 2rem;
  color: #374151;
  font-size: 0.85rem;
  border-top: 1px solid #1e3a5f;
}
/* GitHub链接样式 */
.github-link {
  color: #64748b;
  text-decoration: none;
  transition: color 0.3s;
}

.github-link:hover {
  color: #38bdf8;
  text-decoration: underline;
}
</style>