# 冷原子期末作业：

![作业要求](https://github.com/cold-atom-final/our-library/blob/main/pics/homework%20description.png)

## 备注
* 应当了解FHM的相图，再查询各方法对各相及相变的研究
* 还应当了解冷原子实现各种功能的技术，如光晶格、温度测量、自旋探测等
* 好像不同维数的FHM行为还不一样

## 自定义缩略符号
* FHM = fermi hubbard model

## 主题列表与相关文献

使用APA 6th格式

### (可能有用的)综述单列于此
* (GYC has read)Gross, C., & Bloch, I. (2017). Quantum simulations with ultracold atoms in optical lattices. Science, 357(6355), 995-1001. doi:10.1126/science.aal3837

    > * 冷原子的优势：
    >     1. 可控 Not only can the geometry, dimensionality, disorder, and depth of the lattice be controlled, lattices can also be engineered that carry effective magnetic fields (13)以及both the interactions and the doping can be continuously tuned （for fermions）
    >     2. 单原子分辨率成像 Fundamentally new observation tools based on quantum gas microscopes allow observation and control of quantum matter at the level of individual atoms. 也可以实现单原子操控 Soon after the single-atom–resolved detection, precise manipulation techniques were added to the microscope toolbox, allowing for local control
of individual atoms.
    >     3. 闭系，但似乎对Fermi Hubbard model(FHM)的研究意义不大 ultracold atoms can be highly isolated from the environment, allowing the exploration of fundamental phenomena in statistical physics.
    > * bose Hubbard model的重要实验现象+模拟对象
    >     1. 有超流与莫特绝缘体两相
    >     2. Higgs mode
    >     3. 模拟磁现象：ising, heisenberg
    >     4. spin transport use 87Rb
    > * Fermions in optical lattices
    >     1. One of the most active problems in optical lattice-based quantum simulation is the realization of the fermionic Hubbard model (73).
    >     2. observation of mott-insulating phase in 2008 (75,76)
    >     3. rich phase diagram.
    >     4. high-resolution microscopy supports in situ observation of fermion gas.
    >     5. entropy redistribution technique(90).
    > * 余下两章讲topological system和dipolar interaction，似乎与我们的主体没有太大关联(但是读完了)
* (GYC has read)Esslinger, T. (2010). Fermi-Hubbard physics with atoms in an optical lattice. Annu. Rev. Condens. Matter Phys., 1(1), 129-152. 
    > * 过于重要，就不写了。应当亲自阅读。
***
### FHM的意义
* 与高温超导联系紧密
    > the strong connection to high-temperature superconductors (6–8), where the Hubbard model is routinely used to model the effective electronic degrees of freedom. (*from Gross, C., & Bloch, I. (2017). Quantum simulations with ultracold atoms in optical lattices. Science, 357(6355), 995-1001. doi:10.1126/science.aal3837*)
* 可以反映铜氧超导的性质
    > The Hubbardmodel—a simplified representation of fermions moving on a periodic lattice—is thought to describe the essential details of copper oxide superconductivity. (*from Hart, R. A., Duarte, P. M., Yang, T.-L., Liu, X., Paiva, T., Khatami, E., . . . Hulet, R. G. (2015). Observation of antiferromagnetic correlations in the Hubbard model with ultracold atoms. Nature, 519(7542), 211-+. doi:10.1038/nature14223*)
### 对FHM的研究（理论+实验）
#### 冷原子
##### 冷原子研究的优势与瓶颈
* 可控性高，不止能控制势场、相互作用等，还能控制单个原子的行为
    > SEE *Gross, C., & Bloch, I. (2017). Quantum simulations with ultracold atoms in optical lattices. Science, 357(6355), 995-1001. doi:10.1126/science.aal3837*
* 所需的算力小
    > experiments now stand at a point where they are about to outperform even the most sophisticated quantum Monte Carlo algorithms on classical computers. (*from Gross, C., & Bloch, I. (2017). Quantum simulations with ultracold atoms in optical lattices. Science, 357(6355), 995-1001. doi:10.1126/science.aal3837*)
##### 冷原子研究相关的文献
* Azurenko, A. M., Chiu, C. S., Ji, G., Parsons, M. F., Kanasz-Nagy, M., Schmidt, R., . . . Greiner, M. (2017). A cold-atom Fermi-Hubbard antiferromagnet. Nature, 545(7655), 462-+. doi:10.1038/nature22362
* Gall, M., Wurz, N., Samland, J., Chan, C. F., & Koehl, M. (2021). Competing magnetic orders in a bilayer Hubbard model with ultracold atoms. Nature, 589(7840), 40-+. doi:10.1038/s41586-020-03058-x
* (GYC has read)Hart, R. A., Duarte, P. M., Yang, T.-L., Liu, X., Paiva, T., Khatami, E., . . . Hulet, R. G. (2015). Observation of antiferromagnetic correlations in the Hubbard model with ultracold atoms. Nature, 519(7542), 211-+. doi:10.1038/nature14223
    > *实现了对三维FHM(6Li)的反铁磁相的观察。创新性地使用布拉格反射，测量不同角度的散射振幅并与理论(量子蒙卡)对比，得到了体系的温度，实现了对新温区中温度的测量。这种温度测量法可以被应用于如二维FHM等多种场合。*但是显然这种方法是破坏性温度测量，只能给出一个经验的温度。从图4也可以看出，测量不确定度很大*
![Hulet, R. G. (2015)](https://github.com/cold-atom-final/our-library/blob/main/pics/Hart%2C%20R.%20A.%2C%20Duarte%2C%20P.%20M.%2C%20Yang%2C%20T.-L.%2C%20Liu%2C%20X.%2C%20Paiva%2C%20T.%2C%20Khatami%2C%20E.%2C%20.%20.%20.%20Hulet%2C%20R.%20G.%20(2015).%20Observation%20of%20antiferromagnetic%20correlations%20in%20the%20Hubbard%20model%20with%20ultracold%20atoms.%20Nature%2C%20519(7542)%2C%20211-%2B.%20doi10..png)
* (GYC has read)Mitra, D., Brown, P. T., Guardado-Sanchez, E., Kondov, S. S., Devakul, T., Huse, D. A., . . . Bakr, W. S. (2018). Quantum gas microscopy of an attractive Fermi-Hubbard system. Nature Physics, 14(2), 173-+. doi:10.1038/nphys4297
    > * 实在是没有什么特殊的事情，很平凡的工作。主要利用冷原子系统实现了一个二维方形晶格的吸引相互作用的模型，并通过特异的分辨方法实现了对于双占据的格子的成像，达到了双占据以及单占据的格子的高分辨图像，并利用这些图像计算了双占据的位置关联函数。最后通过改变holding time表明无论是双占据与单占据数量比还是双占据的位置关联函数都可以作为温度计使用。关联函数对温度尤为敏感。文章将实验结果与量子蒙卡的理论计算结果做拟合，得到了不错的符合的结果，并通过这种方法得到了如温度等系统的参数。
#### 量子点
* Dehollain, J. P., Mukhopadhyay, U., Michal, V. P., Wang, Y., Wunsch, B., Reichl, C., . . . Vandersypen, L. M. K. (2020). Nagaoka ferromagnetism observed in a quantum dot plaquette. Nature, 579(7800), 528-533. doi:10.1038/s41586-020-2051-0
* Hensgens, T., Fujita, T., Janssen, L., Li, X., Van Diepen, C. J., Reichl, C., . . . Vandersypen, L. M. K. (2017). Quantum simulation of a Fermi-Hubbard model using a semiconductor quantum dot array. Nature, 548(7665), 70-+. doi:10.1038/nature23022
* Covey, J. P., Moses, S. A., Gaerttner, M., Safavi-Naini, A., Miecnikowski, M. T., Fu, Z., . . . Ye, J. (2016). Doublon dynamics and polar molecule production in an optical lattice. Nature Communications, 7. doi:10.1038/ncomms11279
#### 量子蒙卡
