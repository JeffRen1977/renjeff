# Firebase 数据库设置说明

## 1. 创建Firebase项目

1. 访问 [Firebase Console](https://console.firebase.google.com/)
2. 点击"创建项目"
3. 输入项目名称（例如：jianfengren-website）
4. 选择是否启用Google Analytics（可选）
5. 点击"创建项目"

## 2. 启用Firestore数据库

1. 在Firebase控制台中，点击左侧菜单的"Firestore数据库"
2. 点击"创建数据库"
3. 选择"测试模式"（用于开发）
4. 选择数据库位置（建议选择asia-southeast1或us-central1）
5. 点击"完成"

## 3. 获取Firebase配置

1. 在Firebase控制台中，点击左侧菜单的"项目设置"（齿轮图标）
2. 滚动到"您的应用"部分
3. 点击"Web"图标（</>）
4. 输入应用名称（例如：jianfengren-website）
5. 点击"注册应用"
6. 复制Firebase配置对象

## 4. 更新网站配置

将复制的Firebase配置替换到 `contact.html` 文件中的配置：

```javascript
const firebaseConfig = {
    apiKey: "your-actual-api-key",
    authDomain: "your-project-id.firebaseapp.com",
    projectId: "your-project-id",
    storageBucket: "your-project-id.appspot.com",
    messagingSenderId: "your-sender-id",
    appId: "your-app-id"
};
```

## 5. 设置Firestore安全规则

在Firebase控制台的"Firestore数据库" > "规则"中，添加以下规则：

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // 允许任何人写入咨询请求
    match /consultationRequests/{document} {
      allow write: if true;
      allow read: if false; // 只有认证用户可以读取
    }
  }
}
```

## 6. 数据结构

提交的咨询请求将存储在 `consultationRequests` 集合中，每个文档包含：

- `serviceType`: 服务类型
- `organizationType`: 机构类型
- `name`: 姓名
- `email`: 邮箱
- `phone`: 电话
- `contactMethod`: 首选联系方式
- `timeline`: 时间安排
- `message`: 消息内容
- `timestamp`: 提交时间
- `status`: 状态（new/in-progress/completed）
- `ipAddress`: IP地址

## 7. 查看提交的数据

1. 在Firebase控制台中，点击"Firestore数据库"
2. 查看 `consultationRequests` 集合
3. 每个文档代表一个咨询请求

## 8. 生产环境安全规则

部署到生产环境时，建议更新安全规则：

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /consultationRequests/{document} {
      allow write: if request.auth != null; // 需要认证
      allow read: if request.auth != null; // 需要认证
    }
  }
}
```
