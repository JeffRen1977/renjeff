# 书籍封面图片设置说明

## 📚 已更新的书籍

我已经更新了网站代码，为以下两本书添加了封面图片支持：

### 1. 《自动驾驶算法与芯片设计》
- **文件名**: `autonomous-driving-algorithms.jpg`
- **路径**: `images/book-covers/autonomous-driving-algorithms.jpg`

### 2. 《硅谷Python工程师面试指南》
- **文件名**: `python-interview-guide.jpg`
- **路径**: `images/book-covers/python-interview-guide.jpg`

## 📁 文件结构

```
images/
├── book-covers/
│   ├── autonomous-driving-algorithms.jpg
│   └── python-interview-guide.jpg
└── profile-photo.jpg
```

## 🔧 如何添加图片

### 方法1：直接保存文件
1. 将《自动驾驶算法与芯片设计》的封面保存为 `autonomous-driving-algorithms.jpg`
2. 将《硅谷Python工程师面试指南》的封面保存为 `python-interview-guide.jpg`
3. 将这两个文件放到 `images/book-covers/` 目录中

### 方法2：使用图片URL
如果您有图片的在线链接，我可以帮您下载并保存。

## ✅ 已完成的更新

- ✅ 更新了HTML结构，将图标替换为图片标签
- ✅ 添加了CSS样式支持图片显示
- ✅ 设置了合适的图片尺寸和圆角效果
- ✅ 添加了图片加载失败时的备用样式

## 🎨 样式特性

- **尺寸**: 80px × 100px（标准书籍比例）
- **圆角**: 8px圆角
- **适配**: 使用`object-fit: cover`确保图片完整显示
- **响应式**: 在不同设备上都能正常显示

## 📝 注意事项

1. **图片格式**: 建议使用JPG或PNG格式
2. **图片质量**: 建议使用高质量图片以获得最佳显示效果
3. **文件大小**: 建议控制在500KB以内以优化加载速度
4. **备用方案**: 如果图片加载失败，会显示原来的图标样式

添加图片文件后，刷新网站即可看到书籍封面效果！
