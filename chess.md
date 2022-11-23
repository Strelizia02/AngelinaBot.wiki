import java.util.ArrayList;
import java.util.List;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class ChinaChess {
    public static void main(String[] args) {
        Board board = new Board(1L, 2L);
        System.out.println(board);
        System.out.println(board.move("车九进九", 1L));
        System.out.println(board);
        System.out.println(board.move("车九进一", 2L));
        System.out.println(board);
        System.out.println(board.move("车九退一", 1L));
        System.out.println(board);
        System.out.println(board.move("车九退一", 2L));
        System.out.println(board);
        System.out.println(board.move("车九平二", 1L));
        System.out.println(board);
        System.out.println(board.move("车九平一", 2L));
        System.out.println(board);
    }
}

class Board {
    private final Chess[][] board = new Chess[9][10];

    private Long p1;

    private  Long p2;

    //本次该红走棋
    public boolean next = true;

    public Board(Long p1, Long p2) {
        //初始化棋盘
        this.p1 = p1;
        this.p2 = p2;
        board[0][0] = new Car(true, 0, 0);
        board[4][0] = new Car(true, 4, 0);
        board[8][0] = new Car(true, 8, 0);

        board[0][9] = new Car(false, 0, 9);
        board[8][9] = new Car(false, 8, 9);
    }

    @Override
    public String toString() {
        StringBuilder sb = new StringBuilder();
        for (int j = 9; j >= 0; j--) {
            sb.append(j);
            for (int i = 0; i < 9; i++) {
                if (board[i][j] == null) {
                    sb.append("口");
                } else {
                    sb.append(board[i][j]);
                }
            }
            sb.append("\n");
        }
        sb.append(" 九八七六五四三二一");
        return sb.toString();
    }

    public Info move(String order, Long user) {
        //移动棋子方法
        boolean isRed;

        //先判断是红棋还是黑棋
        if (user.equals(p1)) {
            isRed = true;
        } else if (user.equals(p2)) {
            isRed = false;
        } else {
            return new Info(false, "没这个玩家");
        }

        if (isRed != next) {
            return new Info(false, "还没轮到你");
        }

        //正则分析一下指令
        Pattern pattern = Pattern.compile("[车马象士将帅炮兵卒前后][车马象士将帅炮兵卒一二三四五六七八九][进退平][一二三四五六七八九]");
        Matcher matcher = pattern.matcher(order);
        if (!matcher.matches()) {
            return new Info(false, "指令错误");
        }

        //获取选择的那枚棋
        Info info = getChess(board, isRed, order.charAt(0), order.charAt(1));
        if (!info.b) {
            //如果选不到，就寄
            return info;
        }

        Chess chess = info.chess;

        switch (order.charAt(2)) {
            case '进':
                Info forward = chess.forward(board, isRed, order.charAt(3));
                if (forward.b) {
                    next = !isRed;
                }
                return forward;
            case '退':
                Info back = chess.back(board, isRed, order.charAt(3));
                if (back.b) {
                    next = !isRed;
                }
                return back;
            case '平':
                Info lateral = chess.lateral(board, isRed, order.charAt(3));
                if (lateral.b) {
                    next = !isRed;
                }
                return lateral;
        }

        return new Info(false, "离谱");
    }

    public Info getChess(Chess[][] board, boolean isRed, char order1, char order2) {
        List<Chess> chessList = new ArrayList<>();
        if (order1 == '前' || order1 == '后') {
            //这个是两个棋子在同一列的情况，采用'前马' or '后马'进行区分
            for (Chess[] chess : board) {
                for (int j = 0; j < board[0].length; j++) {
                    if (chess[j].name == order2 && isRed == chess[j].isRed) {
                        chessList.add(chess[j]);
                    }
                }
            }

            if (chessList.size() == 0) {
                return new Info(false, "没这颗子");
            }

            if (order1 == '前' & isRed || order1 == '后' & !isRed) {
                return new Info(true, chessList.get(0), "成功");
            } else {
                return new Info(true, chessList.get(chessList.size() - 1), "成功");
            }
        } else {
            //普通的选子，比如"车五"
            int x = getIntByCh(order2) - 1;
            if (isRed) {
                x = 8 - x;
            }
            for (int i = 0; i < board[0].length; i++) {
                if (board[x][i] != null && board[x][i].name == order1 && isRed == board[x][i].isRed) {
                    chessList.add(board[x][i]);
                }
            }
            if (chessList.size() > 1) {
                return new Info(false, "可选的太多了");
            }

            if (chessList.size() == 0) {
                return new Info(false, "没这颗子");
            }

            return new Info(true, chessList.get(0), "成功");
        }
    }

    public static int getIntByCh(char order) {
        //汉字转int
        int x = 0;
        switch (order) {
            case '一':
                x = 1;
                break;
            case '二':
                x = 2;
                break;
            case '三':
                x = 3;
                break;
            case '四':
                x = 4;
                break;
            case '五':
                x = 5;
                break;
            case '六':
                x = 6;
                break;
            case '七':
                x = 7;
                break;
            case '八':
                x = 8;
                break;
            case '九':
                x = 9;
                break;
        }
        return x;
    }

}

abstract class Chess {
    ///抽象棋子类，所有棋子都继承他
    char name;
    boolean isRed;

    int x;
    int y;

    //前进方法
    public abstract Info forward(Chess[][] board, boolean isRed, char order);

    //后退方法
    public abstract Info back(Chess[][] board, boolean isRed, char order);

    //平移方法
    public abstract Info lateral(Chess[][] board, boolean isRed, char order);

    //判断路程是否通畅
    public abstract Info isUnblocked(Chess[][] board, int starX, int starY, int endX, int endY);

    @Override
    public String toString() {
        return "" + name;
    }
}

class Car extends Chess {

    public Car(boolean isRed, int x, int y) {
        this.isRed = isRed;
        this.x = x;
        this.y = y;
        this.name = '车';
    }

    @Override
    public Info forward(Chess[][] board, boolean isRed, char order) {
        int step = Board.getIntByCh(order);
        //未来的地址
        int yi;
        if (isRed) {
            yi = y + step;
            if (yi > 9) {
                return new Info(false, "越界了");
            }
        } else {
            yi = y - step;
            if (yi < 0) {
                return new Info(false, "越界了");
            }
        }

        Info info = isUnblocked(board, x, y, x, yi);
        if (info.b) {
            board[x][yi] = this;
            board[x][y] = null;
            y = yi;
        }
        return info;
    }

    @Override
    public Info back(Chess[][] board, boolean isRed, char order) {
        int step = Board.getIntByCh(order);
        int yi;
        if (!isRed) {
            if (y + step <= 9) {
                yi = y + step;
            } else {
                return new Info(false, "越界了");
            }
        } else {
            if (y - step >= 0) {
                yi = y - step;
            } else {
                return new Info(false, "越界了");
            }
        }

        Info info = isUnblocked(board, x, y, x, yi);
        if (info.b) {
            board[x][yi] = this;
            board[x][y] = null;
            y = yi;
        }

        return info;
    }

    @Override
    public Info lateral(Chess[][] board, boolean isRed, char order) {
        int step = Board.getIntByCh(order);
        int xi;
        if (isRed) {
            xi = 9 - step;
        } else {
            xi = step - 1;
        }

        Info info = isUnblocked(board, x, y, xi, y);
        if (info.b) {
            board[xi][y] = this;
            board[x][y] = null;
            x = xi;
        }
        return info;
    }

    @Override
    public Info isUnblocked(Chess[][] board, int starX, int starY, int endX, int endY) {
        if (starX == endX && starY == endY) {
            return new Info(false, "您搁着原地踏步？");
        }

        if (starX == endX) {
            int max = endY;
            int min = starY;
            if (starY > endY) {
                max = starY;
                min = endY;
            }
            for (int j = min + 1; j < max; j++) {
                if (board[starX][j] != null) {
                    return new Info(false, "有阻挡");
                }
            }
        }

        if (starY == endY) {
            int max = endX;
            int min = starX;
            if (starX > endX) {
                max = starX;
                min = endX;
            }
            for (int i = min + 1; i < max; i++) {
                if (board[i][starY] != null) {
                    return new Info(false, "有阻挡");
                }
            }
        }

        if (board[endX][endY] != null && board[endX][endY].isRed == this.isRed) {
            return new Info(false, "你不能吃自己的子");
        }
        return new Info(true, "可行");
    }

    @Override
    public String toString() {
        if (isRed) {
            return "车";
        } else {
            return "車";
        }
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

    @Override
    public String toString() {
        return "Info{" +
                "message='" + message + '\'' +
                ", b=" + b +
                '}';
    }
}