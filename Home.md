Scanner leitor = new Scanner(System.in); 
        System.out.println("Inserir tamanho n");
        
		int n = leitor.nextInt();
		Random rnd = new Random();
		int [] x = new int[n];
		int [] y = new int[n];
                int [] z = new int[n];

		for( int i=0; i<n; i++ ){
			x[i] = rnd.nextInt();
                        System.out.println(x[i]);
                }
		for( int i=0; i<n; i++ ){
			y[i] = rnd.nextInt();
                        System.out.println(y[i]);
                }
                for(int i=0; i<n; i++){
                        z [i] = x[i] * y[i];
                        
                        System.out.println(z[i]);
                }