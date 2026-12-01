```matlab
clc; clear; close all


apertures = [2.5 5 10 20]; % 连续线阵长度与波长的比值
phi = 0:0.1:180;
B = sinc(apertures.' * cosd(phi));
```

# 不同孔径大小时连续线阵均匀加权波束图
```matlab
plot(phi,db(abs(B(1,:))),'-.', ...
     phi,db(abs(B(2,:))),':' , ...
     phi,db(abs(B(3,:))),'--', ...
     phi,db(abs(B(4,:))));


legend('$L/\lambda = 2.5$', ...
       '$L/\lambda = 5$', ...
       '$L/\lambda = 10$', ...
       '$L/\lambda = 20$', ...
       'Interpreter','latex', ...
       'Location','best',...
       'IconColumnWidth',15);


title('不同孔径大小时连续线阵均匀加权波束图');
xlabel('$\phi / (^\circ)$','Interpreter','latex');
ylabel('$20\lg|B(\phi)| / \mathrm{dB}$','Interpreter','latex');
xlim([0 180]);
ylim([-60 5]);
xticks([0 30 60 90 120 150 180]);
grid on;
```

![figure_0.png](./Example3_2_media/figure_0.png)