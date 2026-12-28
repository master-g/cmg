# 仓库定位与构建

> 项目记忆的主题文件，索引与回写状态见 [PROJECT_MEMORY.md](../PROJECT_MEMORY.md)。

## 已验证的事实

<!-- 追加：确认过的决策和约束，每条一行：结论 + 原因 + 来源。同主题改写既有条目，不追加第二条。 -->

- [2026-09-20] epoll_examples 只在 Linux 可构建（依赖 sys/epoll.h 和 librt），macOS 上 cmake --build 到此必然失败，其余全部目标可过；不要按平台条件化，这是个 Linux 学习子项目
- [2026-09-20] 仓库是学习性质的子项目集合（dsaac/landlord/medsr/mph/osmanthus/texas/tlpi/epoll_examples），各自独立演进，不追求统一风格或跨子项目复用；osmanthus 的三段式工作流见 src/osmanthus/README.md
- [2026-09-20] 根 CMakeLists 不设 CMAKE_BUILD_TYPE，默认构建是 -O0，优化档位才暴露的 bug 不会出现在日常构建里（texas_generate 的栈越界就这样藏了下来）；排查内存问题要显式 -DCMAKE_BUILD_TYPE=Release 或加 -fsanitize

## 失败尝试

<!-- 追加：走不通的路径和原因，每条一行。 -->
