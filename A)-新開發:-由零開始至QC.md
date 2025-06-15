1.先在odoo project create task
2.在github create Repo
3. sync repo 到local HDD
4. 把從客戶收集的文件上傳
* Input form
* Process logic
* Output form
* Output report
5. 寫一段Prompt: 要求它先做 需求文件： Functional Requirment Specific, 其中加入要求要用plantuml加入 sequence diagram, data flow diagram, use case diagram.
6. 它會生成 .md
7. 若客人要.docx，則要裝 pandoc
pandoc --reference-doc="/Users/tsli/Documents/Github/o18-Uhbeer-collection/journal_sequence_extensions/doc/X7 User Guide_TS0607.docx" \
--toc --toc-depth=2 -V lang=zh-TW \
--include-before-body="/Users/tsli/Documents/Github/o18-Uhbeer-collection/journal_sequence_extensions/doc/frs_cover.docx" \
-o /Users/tsli/Documents/Github/o18-Uhbeer-collection/journal_sequence_extensions/doc/user_manual_zh_TW.docx \
-s /Users/tsli/Documents/Github/o18-Uhbeer-collection/journal_sequence_extensions/doc/user_manual_zh_TW.md

