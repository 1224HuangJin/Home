<template>
  <div v-if="siteLinks[0]" class="links">
    <div class="line">
      <Icon size="20">
        <Link />
      </Icon>
      <button class="title" :class="{ active: activeTab === 'sites' }" @click="activeTab = 'sites'">
        网站列表
      </button>
      <span class="divider">/</span>
      <button
        class="title"
        :class="{ active: activeTab === 'friends' }"
        @click="activeTab = 'friends'"
      >
        友情链接
      </button>
      <a
        v-if="activeTab === 'friends'"
        class="apply"
        href="https://github.com/Kananosa/kananosa-friends/issues/new?template=friend.yml"
        target="_blank"
        rel="noopener noreferrer"
      >
        申请友链
      </a>
    </div>
    <!-- 网站列表 -->
    <Swiper
      v-if="activeTab === 'sites' && siteLinks[0]"
      key="sites"
      :modules="modules"
      :slides-per-view="1"
      :space-between="40"
      :pagination="{
        el: '.swiper-pagination',
        clickable: true,
        bulletElement: 'div',
      }"
      :mousewheel="true"
    >
      <SwiperSlide v-for="site in siteLinksList" :key="site">
        <el-row class="link-all" :gutter="20">
          <el-col v-for="(item, index) in site" :span="8" :key="item">
            <div
              class="item cards"
              :style="index < 3 ? 'margin-bottom: 20px' : null"
              @click="jumpLink(item)"
            >
              <template v-if="item.iconUrl">
                <img class="icon-img" :src="item.iconUrl" width="26" height="26" />
              </template>
              <template v-else>
                <Icon size="26">
                  <component :is="siteIcon[item.icon]" />
                </Icon>
              </template>
              <span class="name text-hidden">{{ item.name }}</span>
            </div>
          </el-col>
        </el-row>
      </SwiperSlide>
      <div class="swiper-pagination" />
    </Swiper>
    <Swiper
      v-if="activeTab === 'friends'"
      key="friends"
      :modules="modules"
      :slides-per-view="1"
      :space-between="40"
      :pagination="{
        el: '.swiper-pagination-friends',
        clickable: true,
        bulletElement: 'div',
      }"
      :mousewheel="true"
    >
      <SwiperSlide v-for="page in friendLinksList" :key="page[0]?.url">
        <el-row class="link-all" :gutter="20">
          <el-col v-for="(item, index) in page" :span="8" :key="item.url">
            <div
              class="item cards friend-item"
              :style="index < 3 ? 'margin-bottom: 20px' : null"
              :title="item.description || item.name"
              @click="openFriend(item)"
            >
              <img
                v-if="item.avatar"
                class="avatar"
                :src="item.avatar"
                alt=""
                loading="lazy"
                @error="(e) => (e.target.style.display = 'none')"
              />
              <span class="name text-hidden">{{ item.name }}</span>
              <span v-if="item.description" class="desc text-hidden">{{ item.description }}</span>
            </div>
          </el-col>
        </el-row>
      </SwiperSlide>
      <div class="swiper-pagination swiper-pagination-friends" />
    </Swiper>
  </div>
</template>

<script setup>
import { Icon } from "@vicons/utils";
import { computed, onMounted, ref } from 'vue';
// 可前往 https://www.xicons.org 自行挑选并在此处引入
import { Link, Blog, Server, CompactDisc, Cloud, Compass, Toolbox, Fire, LaptopCode, Discord, Spotify, Instagram, Youtube, MailBulk } from "@vicons/fa"; // 注意使用正确的类别
import { mainStore } from "@/store";
import { Swiper, SwiperSlide } from "swiper/vue";
// Import Swiper styles
import 'swiper/css';
import 'swiper/css/pagination';
// Import required modules
import { Pagination, Mousewheel } from 'swiper/modules';
import siteLinks from "@/assets/siteLinks.json";

const store = mainStore();
const modules = [Pagination, Mousewheel];
const activeTab = ref("sites");

// 友链与博客共用 kananosa-friends 名单，运行时拉取；下面是拉取失败时的兜底
const friends = ref([
  {
    name: "夜桜侵雪の主页",
    url: "https://sakurasnow.cn/",
    description: "我永远喜欢哈次捏米库！",
    avatar: "https://cdn.jsdelivr.net/gh/XFJ-YYQF/Picture@main/img/home192.webp",
  },
  {
    name: "泠云的幻想乡",
    url: "https://rhen.cloud",
    description: "趁世界还未重启之前 约一次爱恋",
    avatar: "https://rhen.cloud/avatar.webp",
  },
  {
    name: "advan10",
    url: "https://advan10.com",
    description: "advan10's Home",
    avatar:
      "https://gravatar.com/avatar/3d34dc7afd39c991fc3404f149c95544e8081175bf61747af1017a40e9929c93?s=512",
  },
  {
    name: "1224HuangJin",
    url: "https://1224hj.top",
    avatar: "https://1224hj.top/home-image/icon/logo.png",
  },
]);

const friendLinksList = computed(() => {
  const result = [];
  for (let i = 0; i < friends.value.length; i += 6) {
    result.push(friends.value.slice(i, i + 6));
  }
  return result;
});

const openFriend = (item) => window.open(item.url, "_blank", "noopener");

const loadFriends = async () => {
  try {
    const res = await fetch(
      "https://raw.githubusercontent.com/Kananosa/kananosa-friends/main/friends.json",
    );
    if (!res.ok) return;
    const data = await res.json();
    if (!Array.isArray(data)) return;
    const list = data.filter(
      (item) => item?.name && typeof item.url === "string" && item.url.startsWith("https://"),
    );
    if (list.length) friends.value = list;
  } catch {
    // 用兜底名单
  }
};

// 计算网站链接
const siteLinksList = computed(() => {
  const result = [];
  for (let i = 0; i < siteLinks.length; i += 6) {
    const subArr = siteLinks.slice(i, i + 6);
    result.push(subArr);
  }
  return result;
});

// 网站链接图标
const siteIcon = {
  Blog,
  Server,
  Cloud,
  CompactDisc,
  Compass,
  Toolbox,
  Fire,
  LaptopCode,
  Discord, 
  Spotify, 
  Instagram, 
  Youtube, 
  MailBulk
};

// 链接跳转
const jumpLink = (data) => {
  if (data.name === "音乐" && store.musicClick) {
    if (typeof $openList === "function") $openList();
  } else {
    window.open(data.link, "_blank");
  }
};

onMounted(loadFriends);
</script>

<style lang="scss" scoped>
.links {
  .icon-img {
    display: inline-block;
    vertical-align: middle;
  }
  .line {
    margin: 2rem 0.25rem 1rem;
    font-size: 1.1rem;
    display: flex;
    align-items: center;
    animation: fade 0.5s;
    .title {
      margin-left: 8px;
      padding: 0;
      border: 0;
      background: none;
      color: inherit;
      font: inherit;
      font-size: 1.15rem;
      text-shadow: 0 0 5px #00000050;
      cursor: pointer;
      opacity: 0.55;
      transition: opacity 0.3s;
      &.active,
      &:hover {
        opacity: 1;
      }
    }
    .divider {
      margin-left: 8px;
      opacity: 0.55;
    }
    .apply {
      margin-left: auto;
      font-size: 0.9rem;
      color: inherit;
      opacity: 0.7;
      text-decoration: none;
      &:hover {
        opacity: 1;
      }
    }
  }
  .swiper {
    left: -10px;
    width: calc(100% + 20px);
    padding: 5px 10px 0;
    z-index: 0;
    .swiper-slide {
      height: 100%;
    }
    .swiper-pagination {
      position: static;
      margin-top: 4px;
      :deep(.swiper-pagination-bullet) {
        background-color: #fff;
        width: 18px;
        height: 4px;
        border-radius: 4px;
        transition: opacity 0.3s;
        &:hover {
          opacity: 1;
        }
      }
    }
  }
  .link-all {
    height: 220px;
    .item {
      height: 100px;
      width: 100%;
      display: flex;
      align-items: center;
      flex-direction: row;
      justify-content: center;
      padding: 0 10px;
      animation: fade 0.5s;

      &:hover {
        transform: scale(1.02);
        background: rgb(0 0 0 / 40%);
        transition: 0.3s;
      }

      &:active {
        transform: scale(1);
      }

      .name {
        font-size: 1.1rem;
        margin-left: 8px;
      }
      &.friend-item {
        flex-direction: column;
        gap: 4px;
        text-align: center;
        .avatar {
          width: 40px;
          height: 40px;
          border-radius: 50%;
          object-fit: cover;
        }
        .name {
          margin-left: 0;
          max-width: 100%;
          font-size: 1rem;
        }
        .desc {
          max-width: 100%;
          font-size: 0.8rem;
          opacity: 0.7;
        }
      }
      @media (min-width: 720px) and (max-width: 820px) {
        .name {
          display: none;
        }
      }
      @media (max-width: 720px) {
        height: 80px;
      }
      @media (max-width: 460px) {
        flex-direction: column;
        .name {
          font-size: 1rem;
          margin-left: 0;
          margin-top: 8px;
        }
      }
    }
    @media (max-width: 720px) {
      height: 180px;
    }
  }
}
</style>
