```matlab
clc; clear; close all


M = 10;
d_lambda = [1/2 1 3/2 2].'; % d / lambda
theta_observe = [0 30 90];


u_o = sind(theta_observe);
u = -1:0.001:1;


figure('Position', [100, 100, 500, 700]);
tiledlayout("vertical");


for ii = 1:length(u_o)
    fenzi = sin(pi * M * d_lambda * (u - u_o(ii)));
    fenmu = M * sin(pi * d_lambda * (u - u_o(ii)));
    B = fenzi ./ fenmu;
    B_abs = abs(B);
    B_abs = min(B_abs, 1);
    nexttile
    plot(u,db(B_abs(1,:)), '-.', ...
         u,db(B_abs(2,:)), ':' ,...
         u,db(B_abs(3,:)), '--',...
         u,db(B_abs(4,:)))
    xlim([-1 1])
    ylim([-60 5])
    xticks([-1 -0.75 -0.5 -0.25 0 0.25 0.5 0.75 1])
    yticks([-60 -40 -20 0])
    xlabel('$\sin \theta$','Interpreter','latex')
    ylabel('$20\lg|B(\theta)| / \mathrm{dB}$','Interpreter','latex')
    str = sprintf('$\\theta_\\mathrm{o} = %d ^\\circ$', theta_observe(ii));
    title(str, 'Interpreter','latex')
    grid on;
end 
legend('$d = \lambda / 2$', ......
    '$d = \lambda$', ...
    '$d = 3\lambda / 2$', ...
    '$d = 2\lambda$', ...
    'Interpreter','latex', ...
    'Location','southoutside', ...
    'Orientation','horizontal')
legend('boxoff')
```

![figure_0.png](./Example3_6_media/figure_0.png)

```matlab
uMinusu_o = -2:0.001:2;
fenzi = sin(pi * M * d_lambda * uMinusu_o);
fenmu = M * sin(pi * d_lambda * uMinusu_o);
Bu = fenzi ./ fenmu;
Bu_abs = abs(Bu);
Bu_abs = min(Bu_abs, 1);


figure('Position', [100, 100, 500, 800]);
tiledlayout("vertical");
axs = gobjects(length(d_lambda),1);
title_strs = {'$d = \lambda / 2$','$d = \lambda$','$d = 3 \lambda / 2$','$d = 2 \lambda$'};


for ii = 1:length(d_lambda)
    axs(ii) = nexttile;
    plot(uMinusu_o, db(Bu_abs(ii,:)));
    
    % 设置标题
    set(axs(ii).Title, ...
        'String', title_strs{ii}, ...
        'Interpreter', 'latex');
end


% 坐标轴本身属性，直接批量 set
set(axs, ...
    'XLim', [-2, 2], ...
    'YLim', [-60, 10], ...
    'XTick', [-2 -1.5 -1 -0.5 0 0.5 1 1.5 2], ...
    'YTick', [-60 -40 -20 0], ...
    'XGrid', 'on', 'YGrid', 'on');


% 批量设置所有 xlabel
set([axs.XLabel], 'String', '$u-u_\mathrm{o}$', 'Interpreter', 'latex');


% 批量设置所有 ylabel
set([axs.YLabel], 'String', '$B_\mathrm{u}(u-u_\mathrm{o}) / \mathrm{dB}$', 'Interpreter', 'latex');
```

![figure_1.png](./Example3_6_media/figure_1.png)