# SEMTM0045 – Data Science Methods and Practice
## Individual Research Portfolio - Coursework

---

## Student Information

**Name** : Nithya Dharshini Uthayasankar    
**Student Username** : xa25711    
**Student Number** : 2789572     
**Programme** : MSc Data Science    
**Unit** : SEMTM0045 – Data Science Methods and Practice    
**Theme** : Theme 2 - Machine Learning Evaluation and Validation    
**Topic** : Topic 2 - Using Explainability to Support Evaluation — Benefits and Boundaries  
**Title** : Evaluating SHAP’s Reliability Under Feature Dependence: Co-12 Correctness Thresholds Across Classical ML Models 

---

## Research Question

How does increasing feature dependence affect the Co-12 correctness scores of SHAP explanations for classical machine learning models under real-world tabular datasets, measured by incremental deletion Co-12 correctness scores across datasets of varying Spearman feature correlation, and does this relationship differ across model types, providing model-specific thresholds beyond which SHAP-based model evaluation cannot be relied on?

---

## Repository Structure
```
├── latex/
│   ├── IEEEtran.cls    # IEEE conference class file
│   ├── main.tex    # Main LaTeX source for the report
│   ├── references.bib    # BibTeX reference list (managed via Zotero)
│   └── figures
│     ├── Gantt Chart.png    # 12-week project plan with dependencies and critical path
│     └── Methodology Flowchart.png    # Visual pipeline for the proposed research methodology
│
├── planning/
│   ├── Gantt Chart.png    # 12-week project plan with dependencies and critical path
│   ├── trello_planning.md    # Link of Trello board to be used for the 12-weeks
│   └── Trello/    # Screenshots of Trello board progress for this portfolio by date
│          └── trello_portfolio.md    # Link of Trello board used for this portfolio
│
├── research_evidence/
│   ├── 18paper_search_evidence/    # Search process and zotero screenshots showing proof of evidence
│   ├── CRAAP_evaluations/    # Completed CRAAP evaluation sheets for all 18 papers using workshop handout
│   ├── key_paper_notes/    # Detailed analytical notes for the 6 key papers using workshop handout
│   ├── paper_matrix/    # Comparative matrix across all 18 breadth papers
│   ├── Gap Analysis.pdf    # Written gap analysis identifying the research gap using workshop handout
│   ├── Research Question.pdf    # Final research question with justification using workshop handout
│   └── SMART Objectives.pdf    # Four SMART objectives for the proposed study using workshop handout
│
├── SEMTM0045_Theme2_Topic2_xa25711.pdf    # final Report
│
├── .gitignore
└── README.md
```

---

## Tools Used

| Tool | Purpose |
|------|---------|
| **Overleaf** | LaTeX report writing, synced to this repository via GitHub integration |
| **Zotero** | Reference management - `.bib` file exported directly into `/latex` |
| **Trello** | **Link:** [https://trello.com/b/pp2CoSfu](https://trello.com/b/pp2CoSfu), Task tracking across the project using the Kanban framework used in workshop handout |
| **GitHub** | Version control and audit trail |
| **draw.io** | [Methodology flowchart](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&target=blank&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Methodology%20Flowchart&dark=0#R%3Cmxfile%3E%3Cdiagram%20name%3D%22Methodology%20Flowchart%22%20id%3D%22zGdgAut0rHLufOSCexX0%22%3E7VxZc%2BM2Ev41qnIerCJ469GWj0xlrh17M8nTFkRCEncoQgEhH%2FvrFwAJigcoURYga1JxqjICCIIgvq8bje4GR8509XJP4Hr5CccoHdlW%2FDJybka2bbvAYv%2FwmteiBvi%2BU9QsSBKXdduKh%2BR%2FqKwsb1xskhjljYYU45Qm62ZlhLMMRbRRBwnBz81mc5w2n7qGC9SpeIhg2q39nsR0WdSGdrCt%2FxUli6V8MvAnxZUVlI3LN8mXMMbPtSrnduRMCca0%2BLV6maKUz56cl%2BK%2Bu56r1cAIyuiQG74%2FTd34X85idhM%2BPfz4j%2FXp8ZN3aXd7KTvO6aucA9YPm25WuH5eJhQ9rGHErzwzyFndkq5SVgLs5zxJ0ylOMRH3ObGHwthl9Tkl%2BAeqXQntmeP7%2FA6c0YfySUCWCxIANkPXxVieYLopxzKy%2FZSWDRuj9P%2FaYHnhMhddXLEG7N1eRD%2FyOvu14P8%2BPF59e5S9sVkrOiyulU9FhKKX2qSU83qP8ApR8sqaLGvQu15x2%2FOWJkBiX%2FYSBGW5lIZJWYQlSRdVz1sc2Y8SygNgdYbASvAmi1FczvyB0EIUziMVtH4Uotl8D7RAB7Qg6IH2BlLIrt%2BjDBFIE5zxKc5i9v%2Br6K9NkidFnT7oPasDvWM1offDJvQgMIW9OwR7pozW%2FCdrBdMUpXhB4Iq9%2FhqRhA0Dkfa1r9sLB1JlPp%2FbkZIqsT%2FzPb9FDYuVYZosMlaI2BuIJ5rjiuxoVumF14wuEU0iziC4yfMEcv4UnKooM%2BvcT2TNHU5T%2FJxkC843hq5tIT5EmI45KgRTHOG0e9toejcKGVCWeA3LGltiqRM%2F2ZJiXSRZRNCKzQjvEs%2FFBdDL4vr0qOqOmLJf9jy09k4aZQwAhZAFTSFzLDD2w4acsTpDcuaZ1rFzj%2F%2Bn1LHir4SsVl%2F8tQTKMyo%2F15BGS9bgAa7WqSC9SRKEXQ5UAEsOuE1F6xojgP%2BPoj1G0X5DML38jknKF%2BZ%2FTz%2BUSjZHXMENUbRsYlYz1p4rR6ZxuXWPIN0QXhGjNWKCl0Wv%2B7RVnDxp15D3iKzEqjElKE54XxcrtjVixgjaNxxWrRiRiUFew%2BwHu%2F4Jkh9suRPL1cWSidqhI9Sky6utouzGcpqCbE6TB0ME%2BQw0uWtUQL%2BQOMkgn6zbLMKxUpc%2FrBGU1MaEoFSa11fsztc8yRW3UG6DzxPExdy7vMNC3tm%2BN88vf2f6J4a6rXFgKVaJiddiVxiMveZCAUzxKzzz3Zivg1e9G23pFHokMMlqrMrXgkc9HT%2BXgPKuM8w4lyo7v%2FiIF0leWOvf0IIgZq9zNk15me358Ir9uMOsnhaVf9xfYywL9wTGCRLvJ2rZ6OrarxihfivG9cZdX0HY2jA6nj0GTVvWCz1DDJ2cOUO12LD9rqBfr74KjbZab2hDHenh6ANlTISE673fEMlQWjxwqtogTnEWC%2F%2BE0MS84SkYqXBgBJMWH%2F0OHwPLlMaUqvhsCanFgdVLyCm%2BBLZcYyOaMa3Gl2X%2BKLngamXoJi%2FdFV%2B%2BclJ%2BkJ4GwcEblKKGE61mBHwrbMiGLdA2AK4x5RtETowkEmwv3kMYBHDBFoVc0H9rv1%2ByzdFqUzQgUolzS59tMNEJpCHoSsMEgH2ehtCYfQoUvv6uNLA3pE3Kd%2FeBwWRmWaqdI%2FLFzrGzH%2BQzl0QwvSovrJI4TvsiAU15bO816%2BKkxbUPwh7x%2BUDFVovPGHsJRr3CAplWFXGxz6xXRQ1zNkVPKNVJKeB2OVXVyW5AABqM8j1jjBoU9zlGvyIQeyhQkXDiBw7cF%2Fsxq1%2FLBf93SBIouuJLPyvkKv2lVdMWD0LikSodn0fcVi266TEbrKd8mOHwPpoytP2mpmz54ya%2BMVIPi3ot8Wq2yQ%2Ffw0sduUOrtgjcJvjxGm%2FSF%2FHCiG%2B94Yq%2FQzbL17twHkLnAc8sjYUYUR537yH0TgYe49XqG1UpQIxeEXcxKDT7nnk5egRs5WDsujuBF01htbuhN5YZFi%2FStp%2BMnaAhg8AyFnkGg8KPRznTwgipBXEWeq7XFkQ94Y8%2BsKvlQlbcXX38eH01%2Fa2Gc8eFfagnWjNB2UrBZi5NhX1dD3eWcfPpEkU%2F9ox1QHhHG88VQR%2Bn4yyeNFcZAGxTvhJgPPA3NG9muK2kmUEd1gsf3yXbGEbJXFDpccm08LLw9X6I2Tzx%2Brand6hgmIklKixyz2%2FSym3l6wDHnMdjUDTxnFnVQfN4RSWCBNJ%2F3LXR%2B1VOZyxmKOQoKNRK%2BXInQdttBhxzq%2B%2BgUNZPnc%2Fn9JDl9vONVu2wP5vPF9Ba1V9z8w5cYxlekk8o7uSudmHHGxKhHZ3ZXXqwbiWGmNAlXvBN5e22tubosar5pZAsEN3xIEc96YVt%2FtR8Ef1TNtE4Zc7RU1YTC1vlG%2BvJy9g7x25Hvur2XeX2OgoHcesVIfC11mCNE5GYVvX8lVfU1KDfWknLeOwW06LHLcLV0N4OupTXvznofgd0kVrzXKbW6EH9KOmTHWsBwjUORCsXo8rRGIiH18UDNrOTVpDHQlB%2BJCZvk0Svmfbg%2BK1jA4e1NyS5tkbC%2BOdOmOBUhDlOiB2NmHhaMWk7WzVgEnYwkUFO4TbJu8vqWUiz54Y7pTloHUNotTckza5G5gTnLs1d5oh8Ok4b7i%2BPlpDAiC3wSY7id2YPsJ2fgT6eRvqE506fSYc%2BInFOcCVKYZ7zXErCAxsXw6Pb%2FNjjL%2B%2B6ePgaMZzoxJDtDLVjKL3T9X1YEbuFlC3ks00ZjHpCEcUFlo0I78hmT1Kngr0jhIFGCOUMnTGGdgfDMuJZhRgLmGrpUKRIh6oaFML3JNMMTq%2FgA68Z%2BJs4u439oLVNb7U3pN91urMkbGdMLEdhWu7IBdkRyhah5vdUCTq9akeqBL4HiDbkqSqgl4T%2BUfv9J4d37JWlm5cSbVF4lYWMTUt1Ey%2FU7uLF7W2i9KqgjKegTH%2FOSHFFflqAt41hvqxe4s0252eeDVgZBxbHuWYZFGW2JjsiNU%2BZ%2FDaYVqXuuLTGvivD%2F1WiwR6F1tFAly2u4vm8dF5Jph5u5EqJk4mawW4luI3PvPUGH%2By7wT72BusEhrej038KzDpQlfmuVVhqqGruuu7%2BfF%2Bni6PTc6oZAlWKW39OzlHq2DpMHQ%2BFuxsu%2BYzfw0wDVitJEgDfPYF86%2FSyAq1%2B%2BSGGV0WtftK9Xe7rcTNm3tfMsXegR5V2UmUQ2Cewyx2dDl%2Bg1eMLQgN2eTeOVqQ15du0puojHVTmN73v6qDTsQq0xkmMINQNlBRJQcVU11ARCKzZkN8VnUGJgvuO7WQ4Q61UnLJKxotTNC%2Fyjt90VEdlSNVXeWXWzke0QPwsmKg%2BLLHGVh19HdU3Ek7Q2kR4xk5WOT%2F5NzxCHSlVvfl3H7L1hmrNlwsUB5%2FbaVXtAyPAC8HYWDavY%2FzjD0NPmtYMnw6kXwmOhFPoDZOuOnkG7HFoN2a9k%2BrqBeE4MDbrxj%2BJMPT82UkEaUDqqjZpan0OSXoWToTrsA8JnOYIllKSbpgtV3wi4g0z7itEyWvOd9AKyAPPr2DS%2F6k%2F88fkD0saV075lw0V64ge3dX6LMHE7vDb4HwPOoh9wsNNZtXWHbNoZnDHWaC3KK2JYjXa8%2BUngakxC8C1h4B6zqfrVVstc6xIMV4bX8ZaWwIAfGvcVqxBaIoRgw4SD2DE9ute%2Fbu3Y8lwfMSy7vWi%2FHPYtoXfrrIHWSXA9uwT4qnVTaI4T3Ogm2Tb5iOXpYI8%2F0WUvpYgwg3FTWqNBnpIegA61uHBitsPlRf%2Bxe333p3b%2FwM%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E) and [Gantt chart](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Gantt%20Chart&dark=0#R%3Cmxfile%3E%3Cdiagram%20name%3D%2212-Week%20Gantt%22%20id%3D%22xRdam6DXvf8tVMN-7g4J%22%3E7V1ZV%2BJKF%2F01rnW%2FB12pzHlMGBRnQaX1LYQC0oQEM4j667%2FKUAwJaIg5GKTv7W6hMiC1d506%2B5xTlSOuNnk7dfXp6MrpY%2BuIZfpvR1z9iGVZQWbIj7DlPW5BLKPELUPX7Cdti4aO%2BYGTxuTCYWD2sbdyou84lm9OVxsNx7ax4a%2B06a7rzFZPGzjW6qdO9SHONHQM3cq2ds2%2BP4pbZVZatJ9hcziin4zE5PtNdHpy8k28kd53ZktNXOOIq7mO48evJm81bIW9R%2Fslvq654ej8F3Ox7ee54OLp%2BfTl7fx%2Bomvjl%2Bte41zoBMdr7pI0ef477YOBaVk1x3Lc6C2HaqzMcUec5vmuM8brjgwc219qb0b%2FJe0JxqxI3ycfhMh73TKHNnltkN8Gk4u1V%2Bz6JkFDTQ5MzH4%2FPFuLf8lX3QooUOxxF%2BMxabx1nb8hFcgrS7fJj2Py91S3%2FbCpNtJdP7mY3Bu%2FLX3ppN9OsTPBvvtOThktQcvz8WWzBQ2QwCTg6gnNhvNrF0iQFwkYWwDDFgCGdL7ES%2BuAmR%2FJAwz6FjCW3sOW5rh97NIPsh17LWT3ujf2CmHBMRks5lC8r8JVOjJcqcho9RpXqxwyXVQWLHJC5Lcdo8QfAkosFEr0PTRKwiGgxAGhJIr8blAS9xWlLBY8EBYSL%2B4GC2lfsdhmxAhAKMmsvBuU5ENASQRCSUE78hGUQ0BJgkJJ2ZGPQNnwu2GSgWBCjLQjLwEViSXsHU4KFE5I2JEHgcoNLVQUJ2o1ygeK5XbkRKDDiDRAhRoQx%2B7Ij0AHEWygduP7QEnyKlA8sytXolC8ocY1BGZtVJUeyXRWoZ6i4mQ5wMwqq7O3BNY1hUT%2B%2Bq5JKPRd%2Blp44H9GXm%2BqG6Y9vIxOqyNmOz7fjnQPkybyJcmV6lE6b2CTW5cGYzrsCQdjkfhAUw3%2F%2F9QUlcNw7rMUCs0QUmNQft8UUeUb%2BmY9xZHKCmyK4uRTi1JaXps0CQlbd%2FWBHxGUaWMP664xIi%2FvAuz5pmMf1dgjldHtPmnrXKnte%2FLzphdy23zFBRMuWeQ4tDPgigj1ZqOpNL6eX5dRgjPjGZJzIlBfsUXU8oa%2BWk9yqS6KjLym%2B5btOFsu6a8WVnqJ7x3DmYYmPGb6MsOZmmMPTHeC%2B2VBmGE7HIK59JnrBHYf95MpM4VnjeEUVlvHfYVltfmk%2B8XkrKyZmzeCmPE5SxpMWbvzRUYRMRIUMIX0WJW8RyRC%2BR1sIQn0C9xHdm6YNN0YD6NhuWKloGYQOCiLiKQm0%2BSafFVcSBqaLr9viqikDX3zgy5kRNroz6VJrLXuBy6OSPtq4tl8QvVJv7vhXOqa0UeRl6qtW%2B%2BeCedDwiG398KIZcE8jt8hjLg5q0%2F16QpZSbcwf9QW%2BbcRXqBHIollmq4%2BwTPHDYsGO9gKvcewHYbagPABySM4vyRDbRGqjJL7nXJo4XUsySHC%2BlD6tPrkm5oDE077AML1fe3D8hJS11cnqwIriVkEN2mfCmgdlpYVbRI7CpTY4XKJncNVoXP%2Fe0PJJKEbFDIlSq2fkaGsLEP1TYkJnr2Sodx8Qqjrvh467Y41d2gSf%2F7WxVPXMbDnQaY2AMEtUXz9jAvPISgfkCskbyonTPm5C9%2FGunXcdVyrn3Daw2FmTjVeAtMzIR11QJBK1Fk%2FRGABzPMrJGIqp0GFOYEbb1Py0brvRB2dWOWFJKXpuSnx3ifRKrWa47rYotr01nXIly1qqPPQHAxKvpDmqpSdlsGWJRUpkqyenRbnNE%2BInfItwoBLE9O4YsM2nH6crY5Zf%2B%2Fqpn18jz0%2FGgKW6fuQTIdDM5dcrbJB5xGUt8YXyZZVz6BLc6Z33m1%2FhMmdjsJQS0CYHpntZACcYjsMpJfpl4g7g6qIoqxUAJEXWKi%2BKZQNq3wAcaEX1agPEg87dEweyef0dT8MH9ZWLHvYkhjwJV%2FlOPZU4KKNgNjmEk2HG%2BP6Yo0jx0KFuPhcQulwgUkHHzPICAIUMrlk2j9kNiIjK0DICLlU1%2BEi89VSYFrdVT4whdbFVSlez8tQoQI6tR9cvJ6f%2B190z6xIEy%2BL5MQPK6oocrnNcMAWUn9VigEJDJTcEgrJrcrFgOS5MtYIpy3TxuvZPDP9qFjbD%2BVxXJbACMdNJ4rs11zH846%2FSfUcMSBANAsJxCrFgAQaxiq%2Fbwpl7CoXA1JCGYzdgRNG6g2css1MEMc8GfWhNjfeqmEErm6EcGjYNkYT3R0DhjgBISwxsfhD9Jag8nlCoXxe5Qw5YrLmebDJPDPRP1F2draUnQUjNhx4e181KSIo700slMGrfNBz4XTHQc%2B03%2BJRx2Up0rnW7sMFOwExzSW1Djc%2BkI7cpHehEhBUgED8V2q5TeQmvfGUwEPVwIq5hNrhVCN%2FOURkqISAuPcbd4gclAAVD3XnDmE%2BnXfO1NvQW3Um08DXV4pea0604VWcsTR8G3vhLL%2B8DAjKO4MDfO%2BXsokilFcv%2Fo6lbCja7yBUZYTFuhsS%2BQK7NrYSpqu%2B75q9IGF6ivdGKNqO0gWFl%2Fg18nBhdBogooV0WpUCEBLYQwKkEistf5LtbMx2VQ9pG9V569ZJxGC7H9V6R4uPv%2BY%2BDLcB8StUDVolSy7Rk8rvm1x6tfqWPFmVrN7chtHhlm24eEK%2BUMToOrZwwuP%2FNvoq%2FwPjNRx2e5%2F9k0Qo7036Hdk%2FlCzVISaa%2FEpWVP%2B3UiJL16GNsDGe89sO67yxHeVFmrpl9fToIBzF4WDc%2B7SfDLZfm%2FQ70n4oWcyztEanrdvjjGe9tKgnZHkHG07otIeYXJH%2BjEYDGMMBUSwkM6uUIJHB9miTCsnMyidIFhGVOEGy3iHpGI6bbLIX%2Bt6R5Vep6IwvpOmUcoDNcB4MVzmXoDrcUHw6Apx5uoBIJU350OTSSocbjM9AITFQReA0IfNvlOSEJv1sB4mudi4fmu%2FnEmVG1hRxHTSCKArSYvzQ56GGs1Bf90aLG%2B7vIMogJUFlfeV%2FycXtoJDBNnaV9z67KIPtBiofanZRXPjCK%2FsI3o%2BI8zuKy%2BPq2DVfV%2FONbTx13MKr2XOpGjis977WUwbbP1T%2BJbWeyc4NkUA77kyxYQ6iAEUbW6beMy3Tf%2F%2BE5EAxDDjUStxV5mcYrYBtG6oUSh5WL0qX7NDQcF3yuWlr3Q4Xr%2FcDw5xTe6WYObbZp6Z%2FFvRCqjtGECVnINkOiGiJm8v8ENvBdhalJmbf7Xey6qqNvcCKtmvIbCnVDKLe6Lqmj48fpmA0hoOqxJ1jfojGCpSLphTKHlbPaCsxjZtmXNqR2nm%2BE%2FQmpudBGmE4hErcMOZn0iaIYaGypkqhzGDl8yZLWjHqg7n77FH%2FOUqSDCIH5ZvkzvNsIkAA822ZM3ImvcDLRqzqvFpj6mt5LikCo63iJq0LQG0EqpwBgtYMkPTjKiXmREh1OAcVJkR0H2ncH%2BKV%2Fl4HgRO4Bv4MPjmDVXhfOi4c1x85w7DcrrFo1RYxyDCUsjjn0nGmR3Fo5i%2F2%2FfcENT3wHdI08idWcjT%2BTF93h9j%2F7KtSO5TCMAtYnHx%2FXe2P8rn%2BbxeibdblZJ63K4NtTq98fxei3x07Tz%2BjWgHbjX4%2BaP%2BNkryjBK1CA6ajEPP9lPlBQZN%2BDrVC7QwANFuHIxJ3d7NAWE3KonRSNnxzq%2FukS8PODT1WvjyniaFWYNkorXTufG0gLRSBY%2F3WErnKXatQkm7s2fQqTLhnSzNbS9v97tlsSQ1c124tjPe8a9POImDXJq5QLgG1pIvsvuq6zoy861mOMSadQ5qapkVVTabnU3PlcnnM6hyL30z%2FD3kdysj43RM9YpOvvHQofBse21hN8A1tlFx665i2vwAmvWEly6eUbawxk6sW2Hx5I05MqYFYD2ZuFIE8%2Fz7fwB3xW%2BBeRDj%2FMEF4WV6hyAnLzBvqbwlp4nfvy%2B9usWuSzg1dq7iR3H5xfvjmfYVxP6Hb11MKISnlOzNKMXJm75T2R8DZKfyzSlsgn3HNJakg8uk7EZWEdgx9oSC43FR2kt%2BiVXefZwgEqBw2QjvZlL2cvqIPFV6OxaerslMdR5e1AnTc1hVKa13I9WmVeUVfukgvbxpliwq8pedNEwc13Dv0XvfGxQBa44fSuhcqTDMI8SdQhfMI7SRwuStys%2BLu2M1uXa1UUXbf6q5uWfEmuYC05jImG6ySHeVzXYAXHeiukSBXYun1miGw%2BkDe%2BQ7auxgC7C8ZApvWgQMZeHaHI6GcCNnPQ1THU6IrEoS8kTOLtzjOTs0d%2FBLgaHPMctBjmVX05Ax6ogKGXi7H%2FDvFDeWYJS4bbKcPTl%2BE1%2BTdddvWywYqSvor08KeTw4WXLmcZbPMpGCRdmeLUPLr7EOEYe24KD%2BKkE6Li3LB4GbmThK%2F6%2FgRswW6X0U36d7AO6LBPJy0Gr%2Bcx5Y2RC%2Fj3%2FHLcCTdTheaTTKNjNPdT1mhGJkyNxKU3XKJLbJKhpU5if%2B8ZDVHZQCi561b6Lermr818ymbMtxpP58HS1fRmbw6Zns3w0nKBBPSDyfKPZ4yQbf0vsTQA4qmvqqDYY7gPjphRLRqkZFSJKGU007Pa2CgmSXQbDTlA1KKESt9o0xuFJhXOeMsv7n4WpDYdO01%2FwkhvmeK6cbyezaMOSSuDmNe%2FMq1%2Bt445nczjtOFTjyTukXecZzZtz7tuQGPYx48zlD5cawwKDWOeQGqWhzRh9bu1TiGEUfyrko10qVzGVGTW2pnthhLi3bg0Sr%2Bm3URIwqp4SoisCQpfWDuXg1XdMKu1sacyAIHOuuKOxrJmUpNoeC0m7lTpnwLeCRL%2BbLvv3okZ%2FZegXOft38G8J7XNPOUYHSkQK3CRfnmJG%2BkT8OXno9tw7T%2BGzz3%2BsawNaq3uoPnifxxpw7JxyPpWfkrCw8iI%2Fr9lw8FkzZ%2F8swYTHDOS2%2B3TEs4nzU0S1B6Uzk8f3w9s8XBX77LKVeSaPjDK9Jar52SH6SvNU68OReY69v639nF6zXfG5G22zYBQ1NMcuJHOJ03bXLdVDmTeNvq8XZv0rl4xue1QHi1h5Nn8e%2FHx7V6Ixl%2F5ObjRcPTAu3CHV4MFUdtyMNxrXeJH0YNp3F30XmoP9cvcfepfdGy5KtGvT05mw3eNVc7FdXJe0A%2BShvX396uHI37O5oNnwLp%2FlH1HsdNo1vz%2BNq91nCafNvwL%2FDN21lrILf%2BPE3N8Zk5VlsDcu3V9UNX4dXTTkd3VKfZanCqdfOOuw%2Fk2JRtCB3lfXD3bNy1Lh%2BDu5vZc%2F%2F82ukolx43U4WA%2FfN83zpr1F7wuTKuTzu6HrTN60dDfUJ3o772gS81yxS6%2Bsd03PG0y0dWCNr6S7f93tRn93cf7Xbr7sl0zz9eBN0fay%2BXAyeYvTy8XWp46o%2B6PcS8ut3nJ%2FHhRsXvF7WaX38UWWEyUYaThxrfNbjHy%2FOrq1YDaZ7KNrvKuas%2FWneaZHOG4lxdjGqXjdfWFfrQbp9D%2FdMMJtd3yH9s1NhT8u0GzVpNHnKKfMOOru%2BCO%2BsxkAS2rg1UcvCFmfr2y41w3pzgoBU4Sv1Juvj7JKGHt%2F75I9%2BwfXNw23XcbsyINrl7v8b70iNXt1qaYJy9sT1Dwj3u%2FfVPOBLY5t11c0rO7J3V76MGTQ3ncfLnf2EKz7RxJ%2BFydiLv44EeWH55RpQ54UQJKUhQkMIIirKmIJKcInM8iyQkyIjlaKAg%2BRBi%2BoQTkRUlgSPOKidLqYgFQieMILK8ojCSzDJgGcCcj3z8zfOdxEkpx5UVwRzXfA9y3JsJj26ZtHHCSy%2FxKPCwBfLWdRx%2F2c9z9ekofow81%2Fg%2F%3C%2Fdiagram%3E%3C%2Fmxfile%3E) construction |

---

## Navigation Guide

- To review how papers were evaluated, see `/research_evidence/CRAAP_evaluations/`
- To understand the key papers in depth, see `/research_evidence/key_paper_notes/`
- To have a comparitive idea of all 18 papers at a glance, see `/research_evidence/paper_matrix/`
- To understand the research design decisions, start with `Gap Analysis.pdf`, then `Research Question.pdf`, then `SMART Objectives.pdf`  
- For this portfolio progress, see `/planning/Trello/`
- For the proposed 12-week project plan, see `/planning/trello_planning.md`
- For the proposed methodology, see `/latex/figures/Methodology Flowchart.png`
- To read the report source, go to `/latex/main.tex` and for the report `SEMTM0045_Theme2_Topic2_xa25711.pdf`


