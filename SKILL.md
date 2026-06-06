---
name: netease-playlist-organizer
description: Guide the user to log in to NetEase Cloud Music and establish API access via the browser. After setup, any playlist operation becomes possible.
origin: custom
---

# 网易云音乐 · 歌单操作环境搭建

通过 Playwright 浏览器打开网易云音乐 web 端 → 引导用户扫码登录 → 注入 API 加密层 → 验证 API 可用。

**目标：** 让 Claude Code 处于「可以通过 API 操作歌单」的状态，之后用户可以自由提出各种歌单操作需求。

---

## 前置条件

- Playwright 浏览器可用（通过 `screenshot` MCP 工具）
- `page.evaluate()` 可用

## 工作流

### 第1步：打开网易云音乐

使用 `browser_navigate` 打开 https://music.163.com/

### 第2步：引导用户登录

检查页面是否已登录（通过查看页面右上角是否有用户头像）：

```python
# 检查登录状态：查看页面快照中是否存在用户头像或用户名
# 或者尝试直接调用获取用户信息的 API
```

如果未登录：
1. 使用 `browser_snapshot` 查看页面，找到"登录"按钮
2. 点击登录按钮
3. 等待 QR 码出现
4. 引导用户用手机网易云音乐 APP 扫码登录：
   > **请打开手机网易云音乐 APP → 点击左上角扫一扫 → 扫描屏幕上的二维码**
5. 使用 `browser_wait_for` 等待登录成功（等待页面跳转或用户头像出现）

### 第3步：切换到内容 iframe

网易云音乐 web 端内容是嵌套在 iframe（`contentFrame`）中的：

```python
frames = page.frames()
content_frame = next(f for f in frames if f.name == 'contentFrame')
```

后续 API 调用在 `page` 域执行即可（`page.evaluate()`），不需要在 iframe 内执行。

### 第4步：验证登录状态

```python
# 获取用户信息确认登录成功
user_info = await page.evaluate("""
  // 从 cookie 或页面状态获取用户标识
  document.cookie
""")
```

### 第5步：注入 API 加密层

网易云音乐 Web API 使用 **asrsea 加密算法**（AES-128-CBC 双重加密 + RSA）。幸运的是，页面已经加载了所需的 `CryptoJS` 和 `RSAKeyPair`，只需构造 `api()` 函数。

在 `page.evaluate()` 中执行以下代码来定义 API 层：

```javascript
// ===== 常量 =====
const MODULUS = '00e0b509f6259df8642dbc35662901477df22677ec152b5ff68ace615bb7b725152b3ab17a876aea8a5aa76d2e417629ec4ee341f56135fccf695280104e0312ecbda92557c93870114af6c9d05c4f7f0c3685b7a46bee255932575cce10b424d813cfe4875d3e82047b97ddef52741d546b8e289dc6935b3ece0462db0a22b8e7';
const PUBKEY = '010001';
const IV = '0102030405060708';
const FIRST_KEY = '0CoJUm6Qyw8W8jud';

// ===== 加密函数 =====
function randStr(n) {
  const c = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
  let r = '';
  for (let i = 0; i < n; i++) r += c[Math.floor(Math.random() * c.length)];
  return r;
}

function aes(t, k) {
  return CryptoJS.AES.encrypt(t, CryptoJS.enc.Utf8.parse(k), {
    iv: CryptoJS.enc.Utf8.parse(IV),
    mode: CryptoJS.mode.CBC,
    padding: CryptoJS.pad.Pkcs7
  }).toString();
}

function rsa(t, k, pk) {
  setMaxDigits(256);
  return encryptedString(new RSAKeyPair(pk, '', k), t).replace(/[^\w\/]/g, '');
}

function enc(data) {
  const rk = randStr(16);
  return {
    params: aes(aes(JSON.stringify(data), FIRST_KEY), rk),
    encSecKey: rsa(rk, MODULUS, PUBKEY)
  };
}

// ===== API 调用函数 =====
function api(url, data) {
  return new Promise((resolve) => {
    const e = enc(data);
    const csrf = (document.cookie.match(/__csrf=([^;]+)/) || [])[1] || '';
    const xhr = new XMLHttpRequest();
    xhr.open('POST', url + '?csrf_token=' + csrf, true);
    xhr.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded');
    xhr.withCredentials = true;
    xhr.onload = () => {
      try { resolve(JSON.parse(xhr.responseText)); }
      catch(e) { resolve({error: e.message, raw: xhr.responseText?.slice(0,200)}); }
    };
    xhr.onerror = () => resolve({error: xhr.statusText});
    xhr.send('params=' + encodeURIComponent(e.params) + '&encSecKey=' + encodeURIComponent(e.encSecKey));
  });
}

function sleep(ms) { return new Promise(r => window.setTimeout(r, ms)); }

// ===== 用户信息 =====
async function getCurrentUser() {
  const data = await api('/weapi/w/nuser/account/get', {});
  if (data.code === 200 && data.account) {
    return {
      id: data.account.id,
      nickname: data.profile?.nickname || '',
      avatarUrl: data.profile?.avatarUrl || ''
    };
  }
  return null;
}

// ===== 获取所有歌单 =====
async function getAllPlaylists(uid) {
  const data = await api('/weapi/user/playlist', { uid, limit: 200, offset: 0 });
  if (data.code !== 200) return null;
  return {
    created: data.playlist.filter(p => !p.subscribed),
    subscribed: data.playlist.filter(p => p.subscribed),
    total: data.playlist.length
  };
}

// ===== 歌单详情（含歌曲列表） =====
async function getPlaylistDetail(pid, limit = 2000) {
  const data = await api('/weapi/v6/playlist/detail', { id: pid, n: limit, s: 0 });
  if (data.code !== 200) return null;
  return data.playlist;
}
```

### 第6步：验证 API 可用

注入后，调用 API 验证一切正常：

```python
result = await page.evaluate("""
  api('/weapi/w/nuser/account/get', {}).then(r => ({
    loggedIn: r.code === 200,
    nickname: r.profile?.nickname,
    userId: r.account?.id
  }))
""")
```

### 第7步：告知用户就绪状态

返回一个状态摘要给用户：

```
✅ 网易云音乐 API 已就绪！
👤 用户：{nickname}（ID: {userId}）
📋 创建的歌单：{count} 个
📑 收藏的歌单：{count} 个

你现在可以提出各种歌单操作需求，比如：
• 列出我所有歌单
• 把 A 歌单和 B 歌单合并
• 把收藏歌单全部删除
• 将歌单按语言分类整理
• 删除歌单中重复的歌曲
• 帮我创建一个新的歌单并添加歌曲
……
```

## API 端点参考

所有端点均为 `POST /weapi/{path}`，参数通过上述 `enc()` 加密。

| 端点 | 参数 | 说明 |
|------|------|------|
| `user/playlist` | `{uid, limit, offset}` | 获取歌单列表 |
| `v6/playlist/detail` | `{id, n, s}` | 获取歌单详情及歌曲 |
| `playlist/create` | `{name, privacy}` | 创建歌单 |
| `playlist/delete` | `{pid}` | 删除自己创建的歌单 |
| `playlist/manipulate/tracks` | `{op, pid, trackIds}` | 添加/删除歌曲（op: add/del） |
| `playlist/subscribe` | `{id}` | 收藏歌单 |
| `playlist/unsubscribe` | `{id}` | 取消收藏 |
| `playlist/update` | `{id, name, desc}` | 更新歌单信息 |
| `w/nuser/account/get` | `{}` | 获取当前用户信息 |
| `song/enhance/player/url` | `{ids, br}` | 获取歌曲播放 URL |
| `song/detail` | `{ids}` | 获取歌曲详细信息 |

### 歌曲数据结构

```
tracks[i]: {
  id: number,          // 歌曲ID
  name: string,        // 歌名
  ar: [{id, name}],    // 歌手数组
  al: {id, name, picUrl}, // 专辑信息
  dt: number,          // 时长(ms)
  pop: number,         // 热度
}
```

### 常见错误码

| code | 含义 |
|------|------|
| 200 | 成功 |
| 400 | 请求参数错误 |
| 405 | 操作过于频繁 |
| 501 | 参数格式错误 |
| 404 | 资源不存在 |
| 506 | 歌单收藏数量超过上限 |

## 使用技巧

### 限流应对

- 创建歌单：间隔 ≥ 3 秒
- 添加歌曲：每批 ≤ 500 首，间隔 ≥ 500ms
- 取消收藏：可并发 5 个，每批间隔 200ms
- 获取详情：每 5 个间隔 200ms
- 遇到 405 错误 → 等待 3-5 秒后重试

### Cookie 持久化

如果使用独立的 Playwright 浏览器上下文，建议在登录后保存 cookie：

```python
await page.context().storage_state(path='netease_cookies.json')
```

下次使用时加载：
```python
await context.add_cookies(json.load(open('netease_cookies.json')))
```

这样不需要每次扫码登录。
