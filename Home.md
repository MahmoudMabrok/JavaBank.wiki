/**
 *
 *MO3tamed
 * Beta Version 1.0
 * 25/7 --- 10:15h
 */

import javafx.application.Application;
import javafx.geometry.Insets;
import javafx.scene.Scene;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.control.TextArea;
import javafx.scene.control.TextField;
import javafx.scene.layout.GridPane;
import javafx.stage.Stage;

import java.util.ArrayList;
import java.util.List;

public class test extends Application {



    private ArrayList<Account> list = new ArrayList<>() ;
    public String name ;
    public int accNum ;
    public int balabce  ;
    public  int deposite ;
    public int withdraw ;


    public static void main(String[] args) {
        launch(args);

    }

    @Override
    public void start(Stage primaryStage) {
        //GUI

        //Main Layout
        GridPane grid = new GridPane() ;
        grid.setPadding(new Insets(10,20,10,10));
        grid.setVgap(10);
        grid.setHgap(10);


        //data&&operation

        //accName label
        Label label_accName = new Label ("AccountName");
   //     label_accName.setMinWidth(30);
        GridPane.setConstraints(label_accName , 0 , 0 );

        //accName Text
        TextField text_accName = new TextField() ;
        GridPane.setConstraints(text_accName , 2 , 0 );

        //accNum label
        Label label_accNum = new Label ("AccountNum");
        GridPane.setConstraints(label_accNum , 0 , 1);

        //accNum Text
        TextField text_accNum = new TextField() ;
        GridPane.setConstraints(text_accNum , 2, 1 );

        //accBalance label
        Label label_accBalance = new Label ("AccountBalance");
        GridPane.setConstraints(label_accBalance , 0 , 2 );

        //accBalance Text
        TextField text_accBalance = new TextField() ;
        GridPane.setConstraints(text_accBalance , 2 , 2 );

        //deposite label
        Label label_deposite = new Label ("deposite");
        GridPane.setConstraints(label_deposite , 0 , 3 );

        //deposite Text
        TextField text_deposite = new TextField() ;
        GridPane.setConstraints(text_deposite, 2 , 3 );


        //withdraw label
        Label label_withdraw = new Label ("withdraw");
        GridPane.setConstraints(label_withdraw , 0 , 4 );

        //withdraw Text
        TextField text_withdraw = new TextField() ;
        GridPane.setConstraints(text_withdraw , 2 , 4 );

        /* TextArea */
        Label textArea =new Label();
        textArea.autosize();
        textArea.maxWidth(50);
        //textArea.setEditable(false);


        GridPane.setConstraints(textArea,0 , 9 );

        Button btn_create = new Button("Create") ;
        GridPane.setConstraints(btn_create ,1,5 );
        
        btn_create.setOnAction(e -> {

        accNum = Integer.parseInt(text_accNum.getText().toString()) ;

        if (!isExist(accNum)){
            textArea.setText("");


            name = text_accName.getText().trim().toString() ;
            balabce = Integer.parseInt(text_accBalance.getText().toString() );
            Account  a = new Account(name , accNum ,balabce) ;
            list.add(a) ;

            name= "" ;
            accNum = 0 ;
            balabce = 0 ;

            textArea.setText("Added Successfuly");




        }
        else
        {
            textArea.setText("Error there is error with accNumber ");


        }
                    text_accName.setText(" ");
                    text_accNum.setText("0");
                    text_accBalance.setText("0");
                    text_deposite.setText("0");
                    text_withdraw.setText("0");




                }

        );

        Button btn_delete = new Button("delete ") ;
        GridPane.setConstraints(btn_delete ,1,6 );
        btn_delete .setOnAction(
                e -> {
                accNum = Integer.parseInt(text_accNum.getText().toString() ) ;
                    textArea.setText("Deleting Account ");

                if (isExist(accNum))
                {
                    textArea.setText(" Account has been deleted  ");
                    list.remove(index(accNum)) ;
                }
                else
                {
                    textArea.setText("there is no match account to delete ");

                }
                //clear textFields
                    text_accName.setText(" ");
                    text_accNum.setText("0");
                    text_accBalance.setText("0");
                    text_deposite.setText("0");
                    text_withdraw.setText("0");

                }
        );

        Button btn_display = new Button("display") ;
        GridPane.setConstraints(btn_display,1,7 );
        btn_display.setOnAction(
                e -> {
                   textArea.setText(actionDisplay());
                   if (list.size() == 0 )
                   {
                       textArea.setText("NO account TO display <<<??>>");
                   }
                }
        );

        Button btn_transcation = new Button("transcation") ;
        GridPane.setConstraints(btn_transcation ,1,8 );
        btn_transcation.setOnAction(
                e -> {
                    accNum = Integer.parseInt(text_accNum.getText().toString() );

                    textArea.setText("Transcation");

                    if (isExist(accNum)) {

                     deposite = Integer.parseInt(text_deposite.getText().toString()) ;
                     withdraw = Integer.parseInt(text_withdraw.getText().toString()) ;

                     if (deposite > 0 )
                     {
                         Account ac = list.get(index(accNum)) ;
                         ac.setBalance( ac.getBalance() + deposite);
                         textArea.setText("you have deposited your money ");
                     }
                     else if (withdraw > 0 )
                     {
                         Account ac = list.get(index(accNum)) ;
                         if (ac.getBalance() -withdraw > -1 )
                         {
                             ac.setBalance(ac.getBalance() - withdraw);
                             textArea.setText("you have withdrawn from your money");
                         }
                         else
                         {
                             textArea.setText("NO enough money to withdraw ant m3aksh ya basha ");
                         }
                     }
                    }
                    else
                    {
                        textArea.setText("NO Such Match account  ");
                    }

                    //clear all data field
                    text_accName.setText("****** ");
                    text_accNum.setText("0");
                    text_accBalance.setText("0");
                    text_deposite.setText("0");
                    text_withdraw.setText("0");
                }
        );
        grid.getChildren().addAll(label_deposite,text_deposite,label_withdraw , text_withdraw , btn_create,btn_delete,btn_display,btn_transcation) ;
        grid.getChildren().addAll(label_accName ,text_accName, label_accNum,text_accNum , label_accBalance,text_accBalance , textArea );
        Scene sc = new Scene( grid,800,600 );
        primaryStage.setScene(sc);
        primaryStage.show();

    }

    /**
     * check if an element exists in the list or not
     * @param num
     * @return
     */
    public  boolean isExist(int num)
    {
        for (Account account : list) {
            if (account.getAccNum() == num)
                return true ;
        }
        return  false ;
    }

    /**
     * used to return index of Acoount element  specified by accNum in list
     * @param num value for accNum
     * @return
     */
    public  int  index(int num)
    {
       int  i = 0 ;
        for (Account account : list) {
            if (account.getAccNum() == num)
                return i ;
            else
                i++ ;
        }
        return  i ;
    }

    public  String actionDisplay()
    {

        StringBuilder sb =new StringBuilder("");
        for (Account a : list)
        {
            sb.append(a.print()) ;
            sb.append("\n");
        }
        return sb.toString() ;

    }
    /*public  void createAction (int num )
    {




    }
*/
    /*public  void deleteAction (int num )
    {




    }

*/
    /*public  void deleteAction (int num )
    {




    }
*/








}

