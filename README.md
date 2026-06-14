# 实验4 实现智能图像分类APP实验报告

## 一、实验基本信息

- **实验名称**：实现基于 TensorFlow Lite 的 Android 智能花卉识别 APP

- **实验环境**：MacBook Pro（M2 芯片）、macOS 系统、Android Studio（Apple Silicon 版本，4\.1\+）、Android 真机（开启 USB 调试）

- **参考教程**：[https://blog\.csdn\.net/llfjfz/article/details/123899673](https://blog.csdn.net/llfjfz/article/details/123899673)

- **项目源码**：[https://github\.com/hoitab/TFLClassify](https://github.com/hoitab/TFLClassify)

- **实验目标**：

    1. 完成基于 TensorFlow Lite 的 Android 花卉识别应用构建与真机运行

    2. 深入分析项目代码框架，掌握 CameraX 相机库、ViewModel\+LiveData 架构的核心原理与使用方式

    3. 完成代码上传 GitHub 并编写配套 README 文档

## 二、实验原理

1. **TensorFlow Lite**：Google 推出的移动端轻量化深度学习推理框架，针对移动设备做了体积、功耗和速度优化，支持将训练好的模型部署到 Android/iOS 端执行本地推理，无需联网即可完成图像分类任务。

2. **CameraX**：Android Jetpack 组件库中的相机开发框架，封装了底层 Camera2 的复杂 API，具备生命周期感知能力，可自动处理设备兼容、生命周期管理等问题，支持预览、拍照、图像分析三大核心用例。

3. **MVVM 架构**：项目采用 ViewModel\+LiveData 的 MVVM 开发模式，将 UI 层与业务逻辑层解耦，数据由 ViewModel 统一持有，通过 LiveData 的观察者模式自动驱动 UI 更新，解决了屏幕旋转等配置变更下的数据丢失问题。

## 三、详细实验步骤（M2 Mac 环境）

### 3\.1 开发环境准备

1. **安装 Android Studio**
从 Android 开发者官网下载**Mac with Apple Chip**版本的 Android Studio（要求 4\.1 以上版本），安装完成后首次启动，按照向导完成 Android SDK、Build Tools、Platform Tools 等组件的安装，SDK 默认存储路径为`~/Library/Android/sdk`。

2. **验证命令行工具**
打开 Mac 终端，执行`git --version`确认 Git 可用（Mac 系统自带 Git，若未安装会自动提示安装 Xcode 命令行工具），用于后续克隆项目代码。

### 3\.2 获取项目源码

在终端中进入本地工作目录，执行 Git 命令克隆项目仓库：

```bash
git clone https://github.com/hoitab/TFLClassify.git
```

克隆完成后得到项目目录，项目包含两个核心模块：

- `finish`：完整可运行的参考代码

- `start`：预留 TODO 标记的练习模块，为本次实验的开发对象

### 3\.3 项目导入与 Gradle 同步

1. 启动 Android Studio，选择**Open an Existing Project**，选中本地的`TFLClassify`文件夹并打开。

2. 首次打开项目会自动触发 Gradle 同步，系统将自动下载对应版本的 Gradle Wrapper 与项目依赖。

    > M2 芯片适配说明：若出现 Gradle 架构不兼容问题，可打开`gradle/wrapper/gradle-wrapper.properties`，将 Gradle 版本升级为 7\.0 \+ 的兼容版本；也可配置国内 Maven 镜像源加速依赖下载。
    > 
    > 

3. 同步完成后，在左侧 Project 面板中可清晰查看`start`、`finish`两个模块的完整目录结构。

### 3\.4 导入 TensorFlow Lite 模型

1. 在 Project 面板中右键选中`start`模块，依次选择 **New \> Other \> TensorFlow Lite Model**。

2. 在弹出的导入窗口中，点击`Model location`右侧的文件夹图标，选择`finish`模块下的模型文件：`finish/src/main/ml/FlowerModel.tflite`。

3. 勾选以下两个选项：

    - Create ml directory in main

    - Automatically add build feature and dependencies to build\.gradle
    （GPU 加速依赖可按需勾选，用于提升推理速度）

4. 点击`Finish`完成导入，系统将自动完成两项操作：

    - 在`start/src/main/ml`目录下生成`FlowerModel.tflite`模型文件

    - 在`start`模块的`build.gradle`中添加`mlModelBinding`、TFLite Support 库等依赖

5. 模型参数说明：该模型基于 EfficientNet\-Lite0 训练，输入为尺寸`[1, 224, 224, 3]`的浮点型图像，输出为 5 类花卉的概率数组，形状为`[1, 5]`。

### 3\.5 补全 TODO 核心代码

打开`start`模块下的`MainActivity.kt`文件，按照 TODO 标记依次补全代码：

#### 1\. TODO 1：初始化 TFLite 模型

在`ImageAnalyzer`内部类中添加模型实例，通过懒加载保证模型在子线程初始化，避免阻塞主线程：

```kotlin
// TODO 1: Add class variable TensorFlow Lite Model
private val flowerModel = FlowerModel.newInstance(ctx)
```

#### 2\. TODO 2：图像格式转换

相机输出的原始数据为 YUV 格式，需要先转换为 Bitmap，再封装为模型可接收的`TensorImage`对象：

```kotlin
override fun analyze(imageProxy: ImageProxy) {
    val items = mutableListOf<Recognition>()
    // TODO 2: Convert Image to Bitmap then to TensorImage
    val tfImage = TensorImage.fromBitmap(toBitmap(imageProxy))
    ...
}
```

其中`toBitmap`方法由项目提供的`YuvToRgbConverter`工具类实现，完成 YUV\_420\_888 到 RGB Bitmap 的格式转换。

#### 3\. TODO 3：模型推理与结果排序

调用模型的`process`方法执行推理，获取所有分类结果后按置信度降序排序，取前 N 条用于显示：

```kotlin
// TODO 3: Process the image using the trained model,sort and pick out the top results
val outputs = flowerModel.process(tfImage)
    .probabilityAsCategoryList.apply {
        sortByDescending { it.score } // 按置信度从高到低排序
    }.take(MAX_RESULT_DISPLAY) // 取显示数量上限的结果
```

#### 4\. TODO 4：封装识别结果

将排序后的分类结果封装为`Recognition`数据对象，存入列表供 UI 层渲染：

```kotlin
// TODO 4: Converting the top probability items into a list of recognitions
for (output in outputs) {
    items.add(Recognition(output.label, output.score))
}
```

#### 5\. 移除占位符代码

将原先用于模拟虚拟识别结果的占位代码块注释或删除：

```kotlin
// START - Placeholder code at the start of the codelab. Comment this block of code out.
// for (i in 0..MAX_RESULT_DISPLAY-1){
//     items.add(Recognition("Fake label $i", Random.nextFloat()))
// }
// END - Placeholder code at the start of the codelab. Comment this block of code out.
```

#### 6\. TODO 6（可选）：开启 GPU 加速

若导入时勾选了 GPU 依赖，可通过模型配置启用 GPU 委托，大幅提升推理速度：

```kotlin
// TODO 6.Optional GPU acceleration
val options = Model.Options.Builder()
    .setDevice(Model.Device.GPU)
    .build()
private val flowerModel = FlowerModel.newInstance(ctx, options)
```

### 3\.6 真机运行测试

1. 将 Android 手机通过 USB 连接 M2 MacBook，在手机设置中开启「开发者选项」与「USB 调试」，USB 配置选择文件传输模式。

2. 在 Android Studio 顶部设备选择栏中，选中已连接的真机设备。

3. 点击顶部绿色运行按钮，选择运行`start`模块，等待应用编译安装到手机。

4. 首次启动应用时，在手机端同意相机权限申请，应用将开启实时预览，底部列表实时展示花卉识别结果与置信度。

<img width="344" height="692" alt="3ec6af6495ce2f806827ec9c9409824b" src="https://github.com/user-attachments/assets/f4bac956-2aef-4139-a613-6a635e7afec3" />
<img width="456" height="948" alt="6c11d8ace89e8134962127c57fdc2a9f" src="https://github.com/user-attachments/assets/0590e4ab-ddde-4f56-9adc-b92436d3d091" />
<img width="1764" height="532" alt="846244ab3222cfe8059180a42744841b" src="https://github.com/user-attachments/assets/080df383-8771-4e4d-bdc6-e6389e851cea" />
<img width="352" height="776" alt="6aac668f237869b679ece4b13ea9f876" src="https://github.com/user-attachments/assets/8e1f0e55-4b90-438b-9f98-caa91f2169fa" />


### 3\.7 代码上传与 README 编写

1. 在 Mac 终端进入项目根目录，执行以下命令提交代码到本地 Git 仓库：

    ```bash
    git add .
    git commit -m "完成TFLite花卉识别应用开发，补全所有TODO代码"
    ```

2. 在 GitHub 创建新的远程仓库，按照页面提示将本地代码推送到远程仓库。

3. 在项目根目录编写`README.md`文档，包含项目介绍、功能说明、环境要求、运行步骤、技术栈、效果展示等内容，完整说明项目的使用方式与实现原理。

## 四、核心代码框架分析

### 4\.1 CameraX 相机库架构分析

CameraX 是本项目的核心相机组件，其使用逻辑与优势如下：

1. **生命周期自动绑定**：在`MainActivity`中通过`ProcessCameraProvider`将预览、图像分析等用例与 Activity 生命周期绑定，页面销毁时自动释放相机资源，无需手动管理相机开关，彻底避免内存泄漏。

2. **三大核心用例**

    - 预览用例`Preview`：绑定界面中的`PreviewView`控件，实现相机画面的实时渲染展示

    - 图像分析用例`ImageAnalysis`：通过`ImageAnalyzer`回调逐帧返回相机画面，在后台线程执行 TFLite 推理，不阻塞 UI 主线程

    - 本项目未启用拍照用例，仅使用预览 \+ 分析组合实现实时分类

3. **设备兼容性**：CameraX 封装了底层 Camera2 的厂商适配逻辑，无需针对不同品牌、不同系统版本的手机做单独兼容，大幅降低开发成本。

### 4\.2 ViewModel \+ LiveData 数据视图模型

项目采用 MVVM 分层架构，通过 ViewModel 与 LiveData 实现数据与 UI 的解耦：

1. **RecognitionViewModel**
继承自`AndroidViewModel`，是识别逻辑的核心持有者，内部封装了图像分析的回调处理、识别结果的存储逻辑。其生命周期独立于 Activity，当屏幕旋转、语言切换等配置变更导致 Activity 重建时，ViewModel 中的数据不会丢失。

2. **LiveData 观察者机制**
识别结果以`MutableLiveData<List<Recognition>>`的形式存储在 ViewModel 中。`MainActivity`通过`observe`方法订阅该 LiveData，当模型输出新的识别结果时，LiveData 自动通知观察者，触发 RecyclerView 列表刷新，实现「数据驱动 UI」的开发模式。

3. **完整数据流**：相机帧输入 → ImageAnalyzer 格式转换与模型推理 → ViewModel 更新 LiveData 数据 → Activity 观察到数据变化 → 适配器刷新列表 UI，各层职责清晰，代码可维护性强。

### 4\.3 其他核心组件

- **YuvToRgbConverter**：格式转换工具类，实现相机输出的 YUV\_420\_888 格式到 RGB Bitmap 的转换，是相机原始数据到模型输入格式的关键桥梁。

- **RecognitionAdapter**：RecyclerView 的列表适配器，负责将`Recognition`数据对象渲染为列表项，格式化展示花卉类别名称与置信度百分比。

- **FlowerModel**：由 ML Model Binding 自动生成的模型包装类，封装了模型加载、TensorBuffer 处理、推理执行的全部底层逻辑，开发者只需调用`process`方法即可完成推理，无需手动操作底层张量。

## 五、实验运行结果

1. 应用安装启动后，相机预览画面正常显示，无卡顿、黑屏等问题。

2. 实时识别效果稳定：对准向日葵、雏菊、蒲公英等花卉时，底部列表实时更新分类结果，置信度按从高到低排列。例如对准向日葵时，首位识别结果为`sunflowers`，置信度约 56\.9%，后续依次为 daisy、dandelion 等，与参考教程效果一致。

3. 推理性能流畅：CPU 模式下即可实现实时逐帧分类，无明显延迟；开启 GPU 加速后，推理速度进一步提升。

4. 应用权限、生命周期表现正常：切后台再返回、旋转屏幕时，相机正常恢复，识别数据不会丢失。

## 六、 环境问题与解决方案

1. **Gradle 同步失败或速度极慢**

    - 原因：旧版本 Gradle 不兼容 Apple Silicon 架构，或依赖下载受网络限制

    - 解决方案：升级 Gradle 至 7\.0 及以上兼容版本；在项目`build.gradle`中配置阿里云等国内镜像源加速依赖下载。

2. **真机连接后无法被识别**

    - 原因：手机未开启 USB 调试，或 Mac 端缺少 adb 工具

    - 解决方案：确认手机端已开启开发者选项与 USB 调试，USB 模式选择文件传输；在终端执行`~/Library/Android/sdk/platform-tools/adb devices`查看设备列表，若未识别可尝试插拔数据线、重启手机调试模式。

3. **模型导入后无法引用 FlowerModel 类**

    - 原因：ML Model Binding 未生效，构建缓存未更新

    - 解决方案：检查`start`模块`build.gradle`中是否添加`buildFeatures { mlModelBinding true }`；执行 Build → Clean Project 清理缓存后重新同步 Gradle。

## 七、扩展实验与思考

1. **技术拓展理解**
CameraX 的用例化设计是其核心优势，开发者可根据业务需求自由组合预览、拍照、图像分析能力，无需关心底层相机调度逻辑；而 ViewModel\+LiveData 的组合是 Android Jetpack 架构的核心思想，通过数据驱动 UI 的模式，大幅减少了 Activity 中的代码量，提升了代码稳定性与可测试性。

2. **功能优化方向**

    - 界面优化：为识别结果添加置信度进度条、入场动画，优化 UI 视觉效果

    - 功能扩展：新增相册选图识别功能，支持从本地相册选取图片进行分类；增加类别详情跳转入口

    - 性能优化：开启 NNAPI 硬件加速，针对低端设备做模型量化优化；增加图像裁剪预处理，提升小目标识别准确率

3. 模型拓展：可替换为自定义训练的 TFLite 模型，实现植物识别、物体检测等更多场景的智能应用。

## 八、实验总结

本次实验在 M2 芯片 MacBook Pro 环境下，完整完成了基于 TensorFlow Lite 的 Android 花卉识别应用开发，覆盖了环境搭建、项目导入、模型集成、代码补全、真机调试、代码上传全流程。通过对项目框架的深入分析，系统掌握了 CameraX 相机库的使用原理，以及 ViewModel、LiveData 在 MVVM 架构中的核心作用，理解了移动端 AI 应用的分层设计思想。实验过程中解决了 Apple Silicon 架构下的 Gradle 兼容问题，验证了 TFLite 模型在移动端实时推理的可行性，为后续移动端智能应用的开发打下了扎实基础。
