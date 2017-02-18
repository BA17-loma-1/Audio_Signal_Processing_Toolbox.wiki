## MATLAB implementation of DFT and IDFT

    % Example signal
    t = 0:0.001:0.01;
    N = length(t);
    x = 0.5 + cos(2*pi*3000.*t) + 2*cos(2*pi*6000.*t);
    
    % DFT
    X = zeros(1,N);
    for m=0:N-1
        Xm = 0;
            for n=0:N-1
                Xm = Xm + (x(n+1) * exp(-i*2*pi*m*n/N));
            end
        X(m+1) = Xm;
    end
    
    % IDFT
    xx = zeros(1,N);
    for n=0:N-1
        xn = 0;
        for m=0:N-1
            xn = xn + (X(m+1) * exp(i*2*pi*m*n/N));
        end
        xx(n+1) = 1/N * xn;
    end
