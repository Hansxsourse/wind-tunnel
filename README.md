# 风洞

两台车的 CFD 结果，每个方案只改一处：阻力和前后轴的升力或下压力（按 kg 显示），力来自车身哪里，以及车身周围空气的流动。

- BMW 230i（G42）
- Subaru BRZ（ZD8），带或不带 STI 款天鹅颈尾翼

计算用的是 OpenFOAM（simpleFoam，k-ω SST），速度 150 km/h，地面和车轮会动。

这个仓库只放部署流程。网站本身（页面和结果）在 release `site` 的 `site.tar.gz` 里，由 Actions（`.github/workflows/pages.yml`）发布到 GitHub Pages。
