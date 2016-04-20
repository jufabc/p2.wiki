Scanner leitor = new Scanner(System.in);
        
		
                char algarismo;
                int nBois, nVacas, pontuaçãoBois, erros, pontos, n, tam;  
                
                System.out.println("Inserir quantidade de algarismos do número");
                tam = leitor.nextInt();
                
                int [] numero = new int[tam];
                
		Random rnd = new Random();
                
             /* int a = rnd.nextInt(10);
		int b = rnd.nextInt(10);
                int c = rnd.nextInt(10);        
                int d = rnd.nextInt(10); */
                
                n = rnd.nextInt(10);
                nBois = 0;
                nVacas = 0;
                pontos = 0;
                pontuaçãoBois = 0;
                erros = 0;
                
		for(int i=0; i<numero.length; i++){  
                                                   
                   numero[i] = n;
                   
                   n = rnd.nextInt(10);
                   
               System.out.print(numero[i] + " ");
               
                }
                    for(int i=0; i<numero.length; i++){
                        
                    algarismo = leitor.nextLine().charAt(0);
                    
                    //while(i<4){
                        
                    if(algarismo == numero[i]){
                    
                        nBois = nBois + 1;
                        
                        pontuaçãoBois = nBois;
                        
                        System.out.println("acertou");
                        
                        algarismo = leitor.nextLine().charAt(0);
                        
                        
                        
                    }if(algarismo != numero[i])
                    
                   /* while(algarismo != numero[i])*/{
                    
                    System.out.println("errou");    
                        
                    algarismo = leitor.nextLine().charAt(0);
                    
                    }
                                                           
                    pontos = pontuaçãoBois;
                    
                    if(i == (numero.length - 1)){
                    
                    System.out.println(pontos);
                    
                    }
                    }
                    //System.out.println(numero[i]); 
                  
                    //System.out.print( numero[i] + " "); 