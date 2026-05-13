---
name: 修改XTS工程
description: 自动将当前XTS工程修改为目标类型工程（如：string、array、set等），自动修改所有配置文件并重新生成签名
arguments:
  - name: 工程类型
    description: 目标工程类型，如：string、array、set、map、number等小写工程名
    required: true
    example: string
---

# 修改XTS工程自动化流程

## 前置条件
- 当前处于一个ArkTS XTS工程目录下
- 需要安装Java环境（用于生成签名文件）

## 使用说明
调用此Skill时传入目标工程类型参数，例如：`string`、`array`、`set`、`map`、`number`等

## 执行流程

### 第一步：收集当前工程信息
1. 读取并记录以下文件的当前配置：
   - `AppScope/app.json5` - 记录当前bundleName
   - `BUILD.gn` - 记录当前测试套名和hap_name
   - `Test.json` - 记录当前bundle-name和test-file-name
2. 分析当前工程类型和命名模式

### 第二步：生成目标配置
根据传入的工程类型参数（如 `string`），自动生成：
- **bundleName**: `com.acts.test.{工程类型}test`
- **测试套名**: `Acts{工程类型首字母大写}Test`
- **hap_name**: `Acts{工程类型首字母大写}Test`

示例：
- 参数 `string` → bundleName: `com.acts.test.stringtest`, 测试套名: `ActsStringTest`
- 参数 `array` → bundleName: `com.acts.test.arraytest`, 测试套名: `ActsArrayTest`

### 第三步：修改工程配置文件

#### 1. 修改 AppScope/app.json5
```json
"bundleName": "com.acts.test.{工程类型}test",
```

#### 2. 修改 BUILD.gn
```gni
ohos_js_app_suite("Acts{工程类型首字母大写}Test") {
  test_hap = true
  testonly = true
  certificate_profile = "signature/openharmony_sx.p7b"
  hap_name = "Acts{工程类型首字母大写}Test"
```

#### 3. 修改 Test.json
```json
"bundle-name": "com.acts.test.{工程类型}test",
```
```json
"test-file-name": [
    "Acts{工程类型首字母大写}Test.hap"
],
```

### 第四步：处理签名文件

#### 4.1 检查签名工具目录
- 检查路径：`D:\tools\签名证书工具`
- 如果目录不存在，跳过签名步骤并提示用户

#### 4.2 修改签名模板
修改 `UnsgnedReleasedProfileTemplate.json`：
```json
"bundle-name": "com.acts.test.{工程类型}test",
```

#### 4.3 生成新的签名文件
执行签名命令：
```bash
cd "D:\tools\签名证书工具"
java -jar hap-sign-tool.jar sign-profile \
  -mode "localSign" \
  -keyAlias "OpenHarmony Application Profile Release" \
  -keyPwd "123456" \
  -inFile "UnsgnedReleasedProfileTemplate.json" \
  -outFile "myApplication_ohos_Provision.p7b" \
  -keystoreFile "OpenHarmony.p12" \
  -keystorePwd "123456" \
  -signAlg "SHA256withECDSA" \
  -profileCertFile "OpenHarmonyProfileRelease.pem"
```

#### 4.4 替换工程签名文件
```bash
cd {工程目录}/signature
rm openharmony_sx.p7b
cp "D:\tools\签名证书工具\myApplication_ohos_Provision.p7b" openharmony_sx.p7b
```

### 第五步：验证修改结果
1. 读取修改后的所有配置文件
2. 确认所有bundleName、测试套名、hap_name等配置已正确更新
3. 确认签名文件已成功替换
4. 输出修改摘要报告

## 注意事项
1. 所有替换操作必须准确匹配完整的配置项，避免部分替换导致错误
2. 签名文件生成需要Java环境支持
3. 如果签名工具目录不存在，完成配置文件修改后需提醒用户手动处理签名
4. 工程类型参数应使用小写，如 `string`、`array` 等

## 输出格式
完成修改后，输出清晰的修改报告：
```
✓ 工程修改完成
  - bundleName: {旧值} → {新值}
  - 测试套名: {旧值} → {新值}
  - hap_name: {旧值} → {新值}
  - 签名文件: {已更新/已跳过}
```
