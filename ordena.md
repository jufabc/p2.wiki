Scanner leitor = new Scanner(System.in);
		
                System.out.println("Insira n");
		int n = leitor.nextInt();
		int i;
		double [] x = new double[n];
                
		for( i=0; i<n; i++ ){
                                           
			x[i] = leitor.nextDouble();
                  
                }
                
                for( i=0; i<(n-1); i++ ){
                    
                                                
                        if(x[i] > x[i+1]){
                            
                        double a = x[i];                                                    
                        x[i] = x[i+1];
                        x[i+1] = a;
                            
                        }
                        
                        if(i == (n-2)){
                        
                        for(i=0; i<n; i++){  
                            
                        System.out.println(x[i]);
                        
                        }
                        
                        }
		
                }