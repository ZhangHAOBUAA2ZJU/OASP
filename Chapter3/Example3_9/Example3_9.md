```matlab
clc; clear; close all


d_lambda = linspace(0.01, 0.5, 500).';
phi_o = [0 30 60 90];
```

图 3.14  二元阵指向性

```matlab
G_c = 2 ./ (1 + sinc(2*d_lambda) .* cos(2*pi*d_lambda*cosd(phi_o)));
G_opt = ( 2 - 2*sinc(2*d_lambda) .* cos(2*pi*d_lambda*cosd(phi_o)) ) ...
        ./ ( 1 - sinc(2*d_lambda).^2 );


figure('Position', [100, 100, 400, 600]);
tiledlayout("vertical",'TileSpacing','compact','Padding','compact');
nexttile
plot(d_lambda,G_c(:,1), '-.', ...
     d_lambda,G_c(:,2), ':' ,...
     d_lambda,G_c(:,3), '--',...
     d_lambda,G_c(:,4))
legend('$\phi_\mathrm{o} = 0 ^\circ$', ...
       '$\phi_\mathrm{o} = 30^\circ$', ...
       '$\phi_\mathrm{o} = 60^\circ$', ...
       '$\phi_\mathrm{o} = 90^\circ$', ...
       'Interpreter','latex', ...
       'Location', 'best')
xlabel('$d / \lambda$','Interpreter','latex')
ylabel('$G_\mathrm{c}$','Interpreter','latex')
title('常规波束形成')
nexttile
plot(d_lambda,G_opt(:,1), '-.', ...
    d_lambda,G_opt(:,2), ':' ,...
    d_lambda,G_opt(:,3), '--',...
    d_lambda,G_opt(:,4))
legend('$\phi_\mathrm{o} = 0 ^\circ$', ...
    '$\phi_\mathrm{o} = 30^\circ$', ...
    '$\phi_\mathrm{o} = 60^\circ$', ...
    '$\phi_\mathrm{o} = 90^\circ$', ...
    'Interpreter','latex', ...
    'Location', 'best')
xlabel('$d / \lambda$','Interpreter','latex')
ylabel('$G_\mathrm{opt}$','Interpreter','latex')
title('最佳波束形成')
```

![figure_0.png](./Example3_9_media/figure_0.png)

图 3.15  5 元阵最佳波束形成指向性

```matlab
M = 5;
tau_factor = -(0:M-1).' * cosd(phi_o);


% 构造 |i-j| 基础矩阵，只和阵元序号有关，只算一次
idx = 1:M;
base_abs = abs(idx.' - idx);   % M×M


G_opt = zeros(length(phi_o), length(d_lambda));


for k = 1:length(d_lambda)
    dl = d_lambda(k);
    rho_niso = sinc(2*base_abs*dl);
    p = exp(-1j*2*pi*dl*tau_factor);
    G_opt(:,k) = diag( p' * (rho_niso \ p) );
end  
figure
plot(d_lambda,G_opt(1,:), '-.', ...
    d_lambda,G_opt(2,:), ':' ,...
    d_lambda,G_opt(3,:), '--',...
    d_lambda,G_opt(4,:))
```

```matlabTextOutput
Warning: Imaginary parts of complex X and/or Y arguments ignored.
```

```matlab
legend('$\phi_\mathrm{o} = 0 ^\circ$', ...
    '$\phi_\mathrm{o} = 30^\circ$', ...
    '$\phi_\mathrm{o} = 60^\circ$', ...
    '$\phi_\mathrm{o} = 90^\circ$', ...
    'Interpreter','latex', ...
    'Location', 'best')
xlabel('$d / \lambda$','Interpreter','latex')
ylabel('$G_\mathrm{opt}$','Interpreter','latex')
title('5 元阵最佳波束形成指向性')
```

![figure_1.png](./Example3_9_media/figure_1.png)

图 3.16  5 元阵最佳波束形成波束响应

```matlab
d_lambda = linspace(0.01,0.5,50);   % d / lambda
phi_o = [0 90];
phi = 0:360;
[PHI, D_LAMBDA] = meshgrid(deg2rad(phi), d_lambda);
lowerbound = -40;


figure('Position', [100, 100, 400, 600]);
tiledlayout("vertical",'TileSpacing','compact','Padding','compact');


for ii = 1:length(phi_o)


    tau_factor = -(0:M-1).' * cosd(phi);
    B = zeros(length(d_lambda),length(phi));
    for k = 1:length(d_lambda)
        dl = d_lambda(k);
        rho_niso = sinc(2*base_abs*dl);
        ManifoldMat = exp(-1j*2*pi*dl*tau_factor); 
        p = ManifoldMat(:,phi==phi_o(ii));
        w = (rho_niso \ p) / ( p' * (rho_niso \ p) );
        B(k,:) = w' * ManifoldMat;
    end 


    B_abs = abs(B);


    dB = db(B_abs);
    dB(dB < lowerbound) = lowerbound;


    R = dB - lowerbound;
    [X,Y,Z] = pol2cart(PHI, R, D_LAMBDA); % 其实 Z == lAMBDA_D


    nexttile
    mesh(X, Y, Z, dB); % 用 dB 着色而不用 R 着色是为了让 colorbar 与书上一致
    axis tight
    xlim([-40,40])
    ylim([-40,40])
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
    str = sprintf('$\\phi_\\mathrm{o} = %d ^\\circ$', phi_o(ii));
    title(str, 'Interpreter','latex')
end    
```

![figure_2.png](./Example3_9_media/figure_2.png)