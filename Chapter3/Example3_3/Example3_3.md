```matlab
clc; clear; close all


aperture = 5;                  % 连续线阵长度与波长的比值
theta = -180:0.1:180;          % 观测角度，行向量
theta_observe = [0 30 60 90];  % 波束观察方向


s1 = sind(theta);              % 1 × N
s2 = sind(theta_observe(:));   % M × 1
% 广播运算，直接得到 M×N 矩阵：每行对应一个theta_observe
B = sinc( aperture * (s1 - s2) );  


dB = db(abs(B));
dB(dB < -40) = -40;   % 底限截断


% 绘图
figure('Color','w');
for k = 1:length(theta_observe)
    subplot(2,2,k)
    polarplot(deg2rad(theta), dB(k,:));
    rlim([-40, 0]);
    rticks([-30 -20 -10 0])
    thetaticklabels([0 30 60 90 120 150 180 -150 -120 -90 -60 -30]);
    ax = gca;
    ax.ThetaZeroLocation = "top";
    ax.ThetaDir = "clockwise";
    title(['\theta_o = ',num2str(theta_observe(k)),'^\circ']);
end
```

![figure_0.png](./Example3_3_media/figure_0.png)