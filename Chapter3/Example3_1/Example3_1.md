```matlab
clc; clear; close all


aperture = 5; % 连续线阵长度与波长的比值
phi = linspace(0,pi,500);
B = sinc(aperture * cos(phi)); % MATLAB 中的 sinc 函数已归一化
```

# 垂直面波束图
```matlab
figure(1);
polarplot(phi,abs(B));
rticks([0.5 1]);
thetalim([0 180]);
thetaticks([0 30 60 90 120 150])
ax = gca;
ax.ThetaZeroLocation = "top";   % 零度在上方
ax.ThetaDir = "clockwise";      % 角度顺时针增长
title('(a)垂直面波束图');
```

![figure_0.png](./Example3_1_media/figure_0.png)

# 全方位波束图
```matlab
theta = linspace(0,2*pi,50);
[THETA, PHI] = meshgrid(theta, phi);


% 波束幅度
B_abs = abs( sinc( aperture * cos(PHI) ) );


% 仰角 = 90° - 极角
ELEVATION = pi/2 - PHI;
% 将球面坐标转换为笛卡尔坐标
[X,Y,Z] = sph2cart(THETA, ELEVATION, B_abs); % 用 B_abs 作为距离


figure(2);
mesh(X,Y,Z,B_abs); % 用距离来着色
xlim([-1,1]);
ylim([-1,1]);
zlim([-1,1]);
axis square;
xlabel('$x$','Interpreter','latex'); 
ylabel('$y$','Interpreter','latex'); 
zlabel('$z$','Interpreter','latex');
title('(b)全方位波束图');
```

![figure_1.png](./Example3_1_media/figure_1.png)