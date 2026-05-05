# WIT_GPAcount 🎓

**武汉工程大学**教务系统的绩点转换工具。只需在浏览器控制台粘贴脚本，即可将百分制成绩转换为多种主流的 4.0/5.0 分制绩点。代码由 Gemini 制作。

---

## 📊 绩点算法

| 绩点类型 | 分制 | 适用场景 |
| :--- | :---: | :--- |
| **加权平均分** | 100 | 校内评奖评优、专业排位参考 |
| **总学分** | - | 毕业要求核算、学分清理 |
| **标准 4.0 绩点** | 4.0 | 多数海外高校通用申请标准 |
| **北大 4.0 绩点** | 4.0 | 国内保研、考研及部分名校申请 |
| **WES 4.0 绩点** | 4.0 | 美国/加拿大 WES 机构认证参考算法 |
| **标准 5.0 绩点** | 5.0 | 国内部分高校转学或行政用途 |
| **公式 5.0 绩点** | 5.0 | 特定政策下的计算方式 |

---

## 🛠 使用方法

1. **进入系统**：登录 [武汉工程大学教务网站](https://jwgl.witpt.edu.cn)，依次点击 `信息查询` -> `成绩查询` -> `在校学习成绩查询` -> `进入成绩总览`。
2. **打开控制台**：在成绩总览页面按下 `F12` 键（或右键点击页面选择 `检查` -> 切换到 `Console` 或 `控制台`）。
3. **粘贴运行**：在控制台中粘贴下方提供的代码，按下 `Enter` 键。
4. **获取结果**：页面下方将自动打印出上述所有分制的计算结果。

---

## 💻 脚本代码


[脚本代码](https://github.com/moetuan/WIT_GPAcount/WIT_GPAcount.js "下面代码块里一样的")

**点击下方代码右上角快速复制**

```javascript
(function() {
    // --- Part 1: 数据提取和预处理 ---

    // 定位iframe
    const iframe = document.getElementById('iframeautoheight');
    if (!iframe) {
        console.error("错误：无法找到页面中的iframe框架。");
        return;
    }
    const innerDoc = iframe.contentDocument || iframe.contentWindow.document;

    // 查找成绩表格
    const gradeTable = innerDoc.getElementById('Datagrid1') || innerDoc.querySelector('.datelist');
    if (!gradeTable) {
        console.error("错误：在iframe中无法找到成绩表格。");
        return;
    }

    // 确定'学分'和'成绩'列的索引
    const headers = Array.from(gradeTable.querySelectorAll('tr:first-child th, tr:first-child td'));
    const creditIndex = headers.findIndex(h => h.innerText.trim() === '学分');
    const scoreIndex = headers.findIndex(h => h.innerText.trim() === '成绩');

    if (creditIndex === -1 || scoreIndex === -1) {
        console.error("错误：未能同时定位到'学分'和'成绩'列。请检查表头。");
        return;
    }
    
    // 定义文字成绩到分数的映射
    const gradeToScoreMap = {
        '优秀': 95, '良好': 85, '中等': 75, '及格': 65, '不及格': 50,
        '优': 95, '良': 85, '中': 75, '合格': 65, '不合格': 50
    };

    // 提取所有课程的学分和成绩
    const courses = Array.from(gradeTable.querySelectorAll('tr:nth-child(n+2)'))
        .map(row => {
            const cells = row.querySelectorAll('td');
            if (cells.length <= Math.max(creditIndex, scoreIndex)) return null;

            const credit = parseFloat(cells[creditIndex].innerText.trim());
            let scoreStr = cells[scoreIndex].innerText.trim();
            let score = gradeToScoreMap[scoreStr] || parseFloat(scoreStr);

            // 只处理有有效学分和有效分数的课程
            if (!isNaN(credit) && credit > 0 && !isNaN(score)) {
                return { credit, score };
            }
            return null;
        })
        .filter(Boolean); // 过滤掉无效的课程记录

    if (courses.length === 0) {
        console.error("未能提取到任何有效的课程数据进行计算。");
        return;
    }
    console.log(`成功提取了 ${courses.length} 门有效课程用于计算...`);


    // --- Part 2: 定义多种绩点换算算法 ---

    const gpaAlgorithms = {
        "标准4.0算法": score => {
            if (score >= 90) return 4.0;
            if (score >= 80) return 3.0;
            if (score >= 70) return 2.0;
            if (score >= 60) return 1.0;
            return 0;
        },
        "北大4.0算法": score => {
            if (score >= 90) return 4.0;
            if (score >= 85) return 3.7;
            if (score >= 82) return 3.3;
            if (score >= 78) return 3.0;
            if (score >= 75) return 2.7;
            if (score >= 72) return 2.3;
            if (score >= 68) return 2.0;
            if (score >= 64) return 1.5;
            if (score >= 60) return 1.0;
            return 0;
        },
        "WES 4.0算法": score => { // (常用于北美留学申请)
            if (score >= 85) return 4.0;
            if (score >= 75) return 3.0;
            if (score >= 60) return 2.0;
            return 0; // WES对不及格有多种定义，这里简化为0
        },
        "标准5.0算法": score => {
            if (score >= 90) return 5.0;
            if (score >= 80) return 4.0;
            if (score >= 70) return 3.0;
            if (score >= 60) return 2.0;
            return 0;
        },
        "公式5.0算法 (分数/10-5)": score => {
            if (score < 60) return 0;
            const gpa = score / 10 - 5;
            return Math.max(0, gpa); // 确保绩点不为负
        }
    };

    // --- Part 3: 计算并输出结果 ---

    const results = [];
    let totalCredits = 0;
    let totalWeightedScore = 0;

    // 首先计算总学分和加权平均分
    courses.forEach(course => {
        totalCredits += course.credit;
        totalWeightedScore += course.score * course.credit;
    });
    
    const weightedAverageScore = totalWeightedScore / totalCredits;
    results.push({
        "计算项目": "加权平均分",
        "计算结果": weightedAverageScore.toFixed(4),
        "说明": "Σ(成绩 × 学分) / Σ(总学分)"
    });
    results.push({
        "计算项目": "总学分",
        "计算结果": totalCredits,
        "说明": "所有有效课程的学分总和"
    });


    // 循环使用不同算法计算GPA
    for (const name in gpaAlgorithms) {
        const calculator = gpaAlgorithms[name];
        let totalWeightedGpaPoints = 0;

        courses.forEach(course => {
            const gpaPoint = calculator(course.score);
            totalWeightedGpaPoints += gpaPoint * course.credit;
        });

        const finalGpa = totalWeightedGpaPoints / totalCredits;
        results.push({
            "计算项目": name,
            "计算结果": finalGpa.toFixed(4),
            "说明": "根据该算法将每门课成绩换算为绩点后加权平均"
        });
    }
    
    console.clear();
    console.log(`%c绩点换算结果 (基于 ${courses.length} 门课程, 共 ${totalCredits} 学分)`, "font-weight:bold; font-size: 16px; color: blue;");
    console.table(results);

})();
