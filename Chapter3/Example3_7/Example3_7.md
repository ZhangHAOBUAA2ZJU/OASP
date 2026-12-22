```matlab
clc; clear; close all


M = 10;
d_lambda = linspace(0,0.5,50);   % d / lambda
theta_observe = [0 90];
theta = linspace(0, 2*pi, 1000);
[THETA, D_LAMBDA] = meshgrid(theta, d_lambda);
lowerbound = -40;


figure('Position', [100, 100, 400, 600]);
tiledlayout("vertical",'TileSpacing','compact','Padding','compact');


for ii = 1:length(theta_observe)
    fenzi = sin( pi * M * D_LAMBDA .* ...
                 (sin(THETA)-sind(theta_observe(ii))) );
    fenmu = M * sin( pi * D_LAMBDA .* ...
                     (sin(THETA)-sind(theta_observe(ii))) );
    B = fenzi ./ fenmu;
    B_abs = abs(B);
    B_abs = min(B_abs, 1);


    dB = db(B_abs);
    dB(dB < lowerbound) = lowerbound;


    R = dB - lowerbound;
    [X,Y,Z] = pol2cart(THETA, R, D_LAMBDA); % 其实 Z == lAMBDA_D


    nexttile
    mesh(X, Y, Z, dB); % 用 dB 着色而不用 R 着色是为了让 colorbar 与书上一致
    axis tight
    axis square
    xlabel('$x$','Interpreter','latex')
    ylabel('$y$','Interpreter','latex') 
    zlabel('$\lambda / d$','Interpreter','latex')
    hold on;
    plot3(X(1,:), Y(1,:), D_LAMBDA(1,:), ...
          X(end,:), Y(end,:), D_LAMBDA(end,:));
    hold off;
    c = colorbar;
    c.Label.String = 'dB';
    grid off
    str = sprintf('$\\theta_\\mathrm{o} = %d ^\\circ$', theta_observe(ii));
    title(str, 'Interpreter','latex')
end    
```

![figure_0.png](./Example3_7_media/figure_0.png)