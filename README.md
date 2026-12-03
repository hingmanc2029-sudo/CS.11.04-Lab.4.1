public class Main {

    public static boolean parenthesesCheck(String parens) {
        if (parens.length() % 2 != 0) {
            return false;
        }

        int paranthesis = 0;

        for (int i = 0; i < parens.length(); i++) {
            char c = parens.charAt(i);

            if (c == '(') {
                paranthesis++;
            } else if (c == ')') {
                paranthesis--;
            }

            if (paranthesis < 0) {
                return false;
            }
        }

        return paranthesis == 0;
    }
}
