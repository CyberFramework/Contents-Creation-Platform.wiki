# Introduction

간단한 프로젝트 설명

본 프로젝트는
현재 각광 받고 있는 MR 서비스를
3D 모델만 있으면 누구나 제공할 수 있고 
이를 누구나 사용할 수 있음을 목표로 한다

사용자들은 MR 경험을 가상 물체를 독립적으로 다루는 것 뿐 아니라
ASA 기술을 바탕으로 다른 사용자들과도 MR 경험을 공유할 수 있다

This project to maximize useage of MR, a service that has been in the spotlight recently.<br>
As long as you have a 3d model, anyone can provide MR service, and we aim to make it usable by anyone.<br>

Users can not only handle the MR experience independently of virtual objects, <br>
but also share the MR experience with other users based on ASA technology. <br>







We have recently planned a metaverse platform using [HoloLens](https://www.microsoft.com/en-us/hololens) as a related project, paying attention to the growing interest in the virtual reality industry.

Due to the increase in non-face-to-face activities caused by the Corona Pandemic, interest in the Metaverse platform, a virtual environment that can replace reality, is increasing rapidly.
Metaverse is a new term that combines "meta" which means virtual and transcendental, and "universe," which means the world and the universe.
The goal of our graduation work is to provide an active and interactive metaverse environment where users can share the same experience by utilizing HoloLens' spatial awareness technology.

# Project
 - 대표 이미지

# Contents
 1. Overview - Motivation background, Function & Key features, purpose & Expected Effect
 2. Implementation - installation 환경, (requirement, tool, 기기스펙), library등 api(version), <br>
    a) upload platform<br>
    b) application<br>
    c) database<br>
    d) Entire structure<br>
 3. Demo - sample code, 결과
 4. Etc - marketing plan, members, comment

## Etc
### Members
Kim min gyeong alice4813@naver.com [zlaepek](https://github.com/zlaepek)

[Microsoft Azure Special Anchor](https://docs.microsoft.com/ko-kr/azure/spatial-anchors/overview) is the core technology of our project. This technology makes it possible to share spatial coordinates of objects based on scanned information on the surrounding environment.

The specific operation method makes the real space 3D mesh based on information such as distance and brightness calculated through the HoloLens, etc.,
If you install a virtual object here, you can save the ID and coordinates on the server.

In short, virtual objects are placed in reality and stored.