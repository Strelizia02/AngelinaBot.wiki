import java.util.ArrayList;
import java.util.List;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class ChinaChess {
    public static void main(String[] args) {
        System.out.println(new Board().move("炮八进五"));
    }
}

class Board {
    private Chess[][] board = new Chess[9][10];

    private Long p1;

    private  Long p2;

    public Info move(String order, Long user) {
        boolean isRed = user.equals(p1);
        Pattern pattern = Pattern.compile("[车马象士将炮兵卒前后][车马象士将炮兵卒一二三四五六七八九][进退平][一二三四五六七八九]");
        Matcher matcher = pattern.matcher(order);
        if (!matcher.matches()) {
            return new Info(false, "指令错误");
        }

        Info info = getChess(board, isRed, order.charAt(0), order.charAt(1));
        if (!info.b) {
            return info;
        }

        Chess chess = info.chess;

        switch (order.charAt(2)) {
            case '进':
                return chess.forward(board, isRed, order.charAt(3));
            case '退':
                return chess.back(board, isRed, order.charAt(3));
            case '平':
                return chess.lateral(board, isRed, order.charAt(3));
        }

        return new Info(false, "离谱");
    }

    public Info getChess(Chess[][] board, boolean isRed, char order1, char order2) {
        if (order1 == '前' || order1 == '后') {
            List<Chess> chessList = new ArrayList<>();
            for (Chess[] chess : board) {
                for (int j = 0; j < board[0].length; j++) {
                    if (chess[j].name == order2 && isRed == chess[j].isRed) {
                        chessList.add(chess[j]);
                    }
                }
            }

            if (chessList.size() == 0) {
                return new Info(false, "没这颗子");;
            }

            if (order1 == '前' & isRed || order1 == '后' & !isRed) {
                return new Info(true, chessList.get(0), "成功");
            } else {
                return new Info(true, chessList.get(chessList.size() - 1), "成功");
            }
        } else {
            List<Chess> chessList = new ArrayList<>();
            int x = getX(isRed, order2);
            for (int i = 0; i < board[0].length; i++) {
                if (board[x][i].name == order1 && isRed == board[x][i].isRed) {
                    chessList.add(board[x][i]);
                }
            }
            if (chessList.size() > 1) {
                return new Info(false, "可选的太多了");;
            }

            if (chessList.size() == 0) {
                return new Info(false, "没这颗子");;
            }

            return new Info(true, chessList.get(0), "成功");
        }
    }

    public int getX(boolean isRed, char order) {
        int x = 0;
        switch (order) {
            case '一':
                x = 0;
                break;
            case '二':
                x = 1;
                break;
            case '三':
                x = 2;
                break;
            case '四':
                x = 3;
                break;
            case '五':
                x = 4;
                break;
            case '六':
                x = 5;
                break;
            case '七':
                x = 6;
                break;
            case '八':
                x = 7;
                break;
            case '九':
                x = 8;
                break;
        }

        if (!isRed) {
            x = 8 - x;
        }

        return x;
    }

}

class Chess {
    char name;
    boolean isRed;

    int x;
    int y;

    public Info forward(Chess[][] board, boolean isRed, char order) {
        return new Info(false, "离谱");
    }

    public Info back(Chess[][] board, boolean isRed, char order) {
        return new Info(false, "离谱");
    }

    public Info lateral(Chess[][] board, boolean isRed, char order) {
        return new Info(false, "离谱");
    }

}

class Info {
    String message;
    Chess chess;
    boolean b;

    public Info(boolean b, String message) {
        this.message = message;
        this.b = b;
    }

    public Info(boolean b, Chess chess, String message) {
        this.message = message;
        this.chess = chess;
        this.b = b;
    }
}