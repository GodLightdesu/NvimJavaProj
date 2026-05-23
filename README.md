# Maven 多模組專案建立指南 (支援 Neovim / nvim-java 測試)

建立一個乾淨的 Maven 多模組專案，並預設配置好 JUnit 5（Jupiter），以完美對接 `nvim-java` 與 JDTLS 測試環境。

---

如果你想換專案，只要改上面四個值即可。

### 1. 進入工作區目錄
選擇你希望存放專案的資料夾：
```bash
projects_folder=~/Documents/Coding/java/Projects
cd "$projects_folder"
```

### 2. 建立 Parent 專案
先用 `quickstart` 建立，再手動把 `packaging` 類型改為 `pom`，這樣流程更一致，也方便後續擴充成多模組專案。
```bash
project_package=com.kaitohina # need to change
project_name=project-name # need to change
```
```bash
mvn archetype:generate -DgroupId=$project_package -DartifactId=$project_name -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.5 -DinteractiveMode=false
```

### 3. 手動修改 Parent 的 packaging 為 pom，並清理目錄
打開 `pom.xml`，把 packaging 設成 `pom`，再刪除 quickstart 生成的預設樣板檔案，保持父專案乾淨。quickstart 產生的 `pom.xml` 通常沒有 `<packaging>jar</packaging>`，所以這裡要直接插入 `packaging`，不要用替換。
```bash
cd "$project_name"
sed -i '' '/<modelVersion>4.0.0<\/modelVersion>/a\
    <packaging>pom</packaging>' pom.xml
rm -rf src
```
檢查一下：
```bash
grep -n '<packaging>' pom.xml
```

### 4. 建立子模組 (Module)
使用 1.5 版的 quickstart 原型。它預設支援 Java 8 並包含 JUnit 4.13.2 (或更高版)，確保 `nvim-java` 能順利編譯及執行測試。
```bash
project_package=com.kaitohina # need to change
module_name=module-name # need to change
```
```bash
mvn archetype:generate -DgroupId=$project_package -DartifactId=$module_name -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.5 -DinteractiveMode=false
```

### 5. 將子模組連結至 Parent 的 pom.xml

mvn 應該已經自動完成了。

### 6. 清理預設樣板類別 (可選)
刪除 archetype 預設生成的 `App.java`，方便我們建立自己的程式架構。
> 注意：`$project_package_path` 即為將套件的 `.` 替換為 `/` 的路徑格式，例如 `com/example`。
```bash
module_name=module-name # need to change
project_package=com.kaitohina # need to change
project_package_path=${project_package//./\/}
```
```bash
rm -f "$module_name"/src/main/java/"$project_package_path"/App.java
rm -f "$module_name"/src/test/java/"$project_package_path"/AppTest.java
```

### 7. 建立主程式與測試類別
我們建立一組 `Main.java` 和對應的單元測試 `MainTest.java` 作為範例。

**建立主程式：**
```bash
module_name=module-name # need to change
project_package=com.kaitohina # need to change
class_name=Main # need to change
project_package_path=${project_package//./\/}
```
```bash
mkdir -p "$module_name"/src/main/java/"$project_package_path"/"$class_name"/
cat > "$module_name"/src/main/java/"$project_package_path"/"$class_name"/"$class_name".java << EOF
package $project_package.$class_name;

import java.util.List;
import java.util.ArrayList;

public class $class_name {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("Hello from Maven multi-module!");
        System.out.println(list);
    }
}
EOF
```

**建立測試類別 (JUnit 5)：**
```bash
module_name=module-name # need to change
project_package=com.kaitohina # need to change
test_class_name=MainTest # need to change
project_package_path=${project_package//./\/}
```
```bash
mkdir -p "$module_name"/src/test/java/"$project_package_path"/"$test_class_name"
cat > "$module_name"/src/test/java/"$project_package_path"/"$test_class_name"/"$test_class_name".java << EOF
package $project_package.$test_class_name;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertTrue;

public class ${test_class_name} {
    @Test
    public void testMain() {
        assertTrue(true, "環境設定成功，測試通過！");
    }
}
EOF
```

### 8. 執行宣告階段編譯 (JDTLS 必備)
執行 `test-compile` 可準備好完整類路徑與測試依賴，供 `nvim-java`（底層依賴 JDTLS）解析。如果在這一步報錯，編輯器通常就無法正確執行測試。
```bash
mvn clean test-compile
```

### 9. 進入開發
準備就緒，用 Neovim 打開你的 Java 檔案即可開始寫扣與跑測試！
```bash
projects_folder=~/Documents/Coding/java/Projects # need to change
project_name=project-name # need to change
module_name=module-name # need to change
project_package=com.kaitohina # need to change
project_package_path=${project_package//./\/}
class_name=Main # need to change
```
```bash
cd "$projects_folder"/"$project_name"
nvim "$module_name"/src/main/java/"$project_package_path"/"$class_name"/"$class_name".java

```
