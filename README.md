import java.util.Scanner;
public class QuizGamewithScoreboard {
    public static void main(String[] args)
    {
        Scanner sc = new Scanner(System.in);

        System.out.println("===============================================");
        System.out.println("\nWELCOME TO QUIZ GAME\n");
        System.out.println("===============================================");
        System.out.println("Select a Quiz Category: ");
        System.out.println("1. Sports");
        System.out.println("2. General Knowledge");
        System.out.println("3. Movies or Series");
        System.out.println("Enter your choice (1-3): ");

        int categoryChoice = sc.nextInt();

        String questions[];
        String options[][];
        char answerKeys[];

        switch(categoryChoice)
        {
            case 1: 
                System.out.println("******** SPORTS ********");
                questions = new String[]
                {
                    "1. Who won the FIFA World Cup in 2018 ?",
                    "2. Which Indian Criceter is knowsn as the 'God of Cricket' ?",
                    "3. Which Indian sport is included in the Asian Games ?",
                    "4.The Olympic Games are held every: ",
                    "5. Which team won the ICC Champions Trophy 2025 ?",
                    "6. How many players are there in a cricket team ?",
                    "7. Which country invented basketball ?",
                    "8. Who is the fastest man in the world ?",
                    "9. Which Indian athlete won an Olympic gold medal in javelin throw ?",
                    "10. Who is known as the 'Flying Sikh' ?"
                };

                options = new String[][]
                {
                    {"(A) France", "(B) Croatia", "(C) Germany", "(D) Brazil"},
                    {"(A) Virat Kohli", "(B) Sachin Tendulkar", "(C) MS Dhoni", "(D) Rohit Sharma"},
                    {"(A) Kabaddi", "(B) Cricket", "(C) Football", "(D) Hockey"},
                    {"(A) 2 years", "(B) 3 years", "(C) 4 years", "(D) 5 years"},
                    {"(A) India", "(B) Pakistan", "(C) England", "(D) Australia"},
                    {"(A) 9 players", "(B) 10 players", "(C) 11 players", "(D) 12 players"},
                    {"(A) USA", "(B) Canada", "(C) Australia", "(D) UK"},
                    {"(A) Usain Bolt", "(B) Carl Lewis", "(C) Michael Johnson", "(D) Justin Gatlin"},
                    {"(A) Neeraj Chopra", "(B) Anju Bobby George", "(C) Dutee Chand", "(D) P.T Usha"},
                    {"(A) Milkha Singh", "(B) Hima Das", "(C) Neeraj Chopra", "(D) Abhinav Bindra"}
                };

                answerKeys = new char[] { 'A', 'B', 'A', 'C', 'A', 'C', 'A', 'A', 'A', 'A' };
                break;
            
            case 2: 
                System.out.println("******** GENERAL KNOWLEDGE ********");
                questions = new String[]
                {
                    "1. What is the capital of India ?",
                    "2. Who is the current President of the United States ?",
                    "3. Which planet is known as the 'Red Planet' ?",
                    "4. Who wrote the play 'Romeo and Juliet' ?",
                    "5. What is the largest ocean in the world ?",
                    "6. Who painted the Mona Lisa ?",
                    "7. What is the chemical symbol for gold ?",
                    "8. Who discovered penicillin ?",
                    "9. What is the tallest mountain in the world ?",
                    "10. Who is known as the 'Father of Computers' ?"
                };

                options = new String[][]
                {
                    {"(A) New Delhi", "(B) Mumbai", "(C) Kolkata", "(D) Chennai"},
                    {"(A) Donald Trump", "(B) Joe Biden", "(C) Barack Obama", "(D) George Bush"},
                    {"(A) Earth", "(B) Venus", "(C) Mars", "(D) Saturn"},
                    {"(A) Charles Dickens", "(B) William Shakespeare", "(C) Jane Austen", "(D) Mark Twain"},
                    {"(A) Arctic Ocean", "(B) Atlantic Ocean", "(C) Indian Ocean", "(D) Pacific Ocean"},
                    {"(A) Vincent van Gogh", "(B) Pablo Picasso", "(C) Leonardo da Vinci", "(D) Michelangelo"},
                    {"(A) Hg", "(B) Ag", "(C) Fe", "(D) Au"},
                    {"(A) Alexander Fleming", "(B) Louis Pasteur", "(C) Marie Curie", "(D) Isaac Newton"},
                    {"(A) Kangchenjunga", "(B) K2", "(C) Mount EverestKangchenjunga", "(D) Lhotse"},
                    {"(A) Charles Babbage", "(B) Alan Turing", "(C) John von Neumann", "(D) Steve Jobs"}
                };

                answerKeys = new char[] { 'A', 'B', 'C', 'B', 'D', 'C', 'D', 'A', 'C', 'A' };
                break;

            case 3: 
                System.out.println("********* MOVIES OR SERIES *********");
                questions = new String[]
                {
                    "1. Who directed the movie 'Inception' ?",
                    "2. Which movie won the Best Picture Oscar in 2020 ?",
                    "3. Who played the character of Iron Man in the Marvel Cinematic Universe ?",
                    "4.Which Infinity Stone is inside Vision's forehead ?",
                    "5. Which Avenger can shrink and grow in size ?",
                    "6. Who is the main villain in the movie 'The Dark Knight' ?",
                    "7. Which Bollywood movie is inspired by the life of mathematician Anand Kumar ?",
                    "8. Which game do the boys love to play in STRANGER THINGS ?",
                    "9. Which Bollywood movie features the dialogue 'All Is Well' ?",
                    "10. Who is the Villain of the series 'STRANGER THINGS' ?"
                };

                options = new String[][]
                {
                    {"(A) Quentin Tarantino", "(B) Steven Spielberg", "(C) Martin Scorsese", "(D) Christopher Nolan"},
                    {"(A) Parasite", "(B) Once Upon a Time in Hollywood", "(C) The Irishman", "(D) Joker"},
                    {"(A) Robert Downey Jr.", "(B) Chris Evans", "(C) Chris Hemsworth", "(D) Mark Ruffalo"},
                    {"(A) Time Stone", "(B) Mind Stone", "(C) Reality Stone", "(D) Soul Stone"},
                    {"(A) Ant-Man", "(B) Hulk", "(C) Thor", "(D) Captain America"},
                    {"(A) Bane", "(B) Two-Face", "(C) The Riddler", "(D) The Joker"},
                    {"(A) Super 30", "(B) 3 Idiots", "(C) Taare Zameen Par", "(D) Chhichhore"},
                    {"(A) Chess", "(B) Monopoly", "(C) Dungeons & Dragons", "(D) Ludo"},
                    {"(A) Munna Bhai M.B.B.S.", "(B) 3 Idiots", "(C) PK", "(D) Taare Zameen Par"},
                    {"(A) Mind Flayer", "(B) Vecna", "(C) Demogorgon", "(D) The Upside Down"}
                };

                answerKeys = new char[] { 'D', 'A', 'A', 'B', 'A', 'D', 'A', 'C', 'A', 'B' };
                break;

                default:
                System.out.println("Invalid category selected. Exiting game.");
                return;

            }

                int score = 0;
        int totalQuestions = questions.length;

        
        for (int i = 0; i < totalQuestions; i++) {
            System.out.println("\n" + questions[i]);
            
            
            for (String option : options[i]) {
                System.out.println("   " + option);
            }

            System.out.print("Your Answer (A, B, C, or D): ");
            char userAnswer = Character.toUpperCase(sc.next().charAt(0));

            
            if (userAnswer == answerKeys[i]) {
                System.out.println("Correct!");
                score++;
            } else {
                System.out.println("Wrong! The correct answer was " + answerKeys[i] + ".");
            }
        }

        
        System.out.println("\n=================================");
        System.out.println("           FINAL SCORE           ");
        System.out.println("==================================");
        System.out.println("You scored: " + score + " / " + totalQuestions);

        
        double percentage = ((double) score / totalQuestions) * 100;
        if (percentage == 100) {
            System.out.println("Performance: Perfect Score!");
        } else if (percentage < 100 && percentage > 30) {
            System.out.println("Performance: Good job!");
        } else if(percentage < 30){
            System.out.println("Performance: Keep practicing!");
        }

    }
}

