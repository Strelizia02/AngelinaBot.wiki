```java
class Move {
    int startX;

    int startY;

    int endX;

    int endY;

    Chess move;

    Chess eat;

    //谁走的
    Long player;

    @Override
    public String toString() {
        return "Move{" +
                "startX=" + startX +
                ", startY=" + startY +
                ", endX=" + endX +
                ", endY=" + endY +
                ", move=" + move +
                ", eat=" + eat +
                ", player=" + player +
                '}';
    }
}

class Defenders extends Chess {

    public Defenders(boolean isRed, int x, int y) {
        this.isRed = isRed;
        this.x = x;
        this.y = y;
        this.name = '士';
    }

    @Override
    public Info forward(Chess[][] board, boolean isRed, char order) {
        int step = Board.getIntByCh(order);
        //未来的地址
        int yi;
        int xi;
        if (order != '四' && order != '五' && order != '六') {
            return new Info(false, "越界了");
        }

        if (isRed) {
            yi = y + 1;
            xi = 9 - step;
        } else {
            yi = y - 1;
            xi = step - 1;
        }

        if (yi < 7 && yi > 2) {
            return new Info(false, "越界了");
        }

        Info info = isUnblocked(board, x, y, xi, yi);
        if (info.b) {
            board[xi][yi] = this;
            board[x][y] = null;
            y = yi;
            x = xi;
        }
        return info;
    }

    @Override
    public Info back(Chess[][] board, boolean isRed, char order) {
        int step = Board.getIntByCh(order);
        //未来的地址
        int yi;
        int xi;
        if (order != '四' && order != '五' && order != '六') {
            return new Info(false, "越界了");
        }

        if (isRed) {
            yi = y - 1;
            xi = 9 - step;
        } else {
            yi = y + 1;
            xi = step - 1;
        }

        if (yi < 0 || yi > 9) {
            return new Info(false, "越界了");
        }

            Info info = isUnblocked(board, x, y, xi, yi);
        if (info.b) {
            board[xi][yi] = this;
            board[x][y] = null;
            y = yi;
            x = xi;
        }
        return info;
    }

    @Override
    public Info lateral(Chess[][] board, boolean isRed, char order) {
        return new Info(false, "士不能平移");
    }

    @Override
    public Info isUnblocked(Chess[][] board, int starX, int starY, int endX, int endY) {
        if (starX == endX) {
            return new Info(false, "您搁着原地踏步？");
        }

        if (board[endX][endY] != null && board[endX][endY].isRed == this.isRed) {
            return new Info(false, "你不能吃自己的子");
        }

        return new Info(true, "可行");
    }

    @Override
    public String toString() {
        if (isRed) {
            return "士";
        } else {
            return "仕";
        }
    }
}

class Marshal extends Chess {

    public Marshal(boolean isRed, int x, int y) {
        this.isRed = isRed;
        this.x = x;
        this.y = y;
        this.name = '帅';
    }

    @Override
    public Info forward(Chess[][] board, boolean isRed, char order) {
        //未来的地址
        int yi;
        if (order != '一') {
            int step = Board.getIntByCh(order);
            Chess eat;
            if (isRed) {
                eat = board[x][y + step];
            } else {
                eat = board[x][y - step];
            }

            if (eat == null || eat.name != '帅' || eat.isRed == isRed) {
                return new Info(false, "只能走一步");
            } else {
                if (isRed) {
                    yi = y + step;
                } else {
                    yi = y - step;
                }
            }
        } else {
            if (isRed) {
                yi = y + 1;
            } else {
                yi = y - 1;
            }
        }

        if ((yi > 2 && yi < 7) || yi > 9 || yi < 0) {
            return new Info(false, "越界了");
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
        if (order != '一') {
            return new Info(false, "只能走一步");
        }
        //未来的地址
        int yi;
        if (isRed) {
            yi = y - 1;
        } else {
            yi = y + 1;
        }

        if ((yi > 2 && yi < 7) || yi > 9 || yi < 0) {
            return new Info(false, "越界了");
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
        //未来的地址
        int xi;
        if (isRed) {
            xi = 9 - step;
        } else {
            xi = step - 1;
        }
        if (x - xi != 1 && x - xi != -1) {
            return new Info(false, "只能走一步");
        }

        if (!(xi >= 3 && xi <= 5)) {
            return new Info(false, "越界了");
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

        if (board[endX][endY] != null && board[endX][endY].isRed == this.isRed) {
            return new Info(false, "你不能吃自己的子");
        }

        if (board[endX][endY] != null && board[endX][endY].name == '帅' && board[endX][endY].isRed != isRed) {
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
            return new Info(true, "将帅会晤");
        }
        return new Info(true, "可行");
    }

    @Override
    public String toString() {
        if (isRed) {
            return "帅";
        } else {
            return "将";
        }
    }
}

class Horse extends Chess {

    public Horse(boolean isRed, int x, int y) {
        this.isRed = isRed;
        this.x = x;
        this.y = y;
        this.name = '马';
    }

    @Override
    public Info forward(Chess[][] board, boolean isRed, char order) {
        int step = Board.getIntByCh(order);
        //未来的地址
        int yi;
        int xi;
        int up = 1;
        if (isRed) {
            xi = 9 - step;
        } else {
            xi = step - 1;
            up = -1;
        }

        if (x - xi == 1) {
            yi = y + 2 * up;
        } else if (x - xi == -1) {
            yi = y + 2 * up;
        } else if (x - xi == 2) {
            yi = y + up;
        } else if (x - xi == -2) {
            yi = y + up;
        } else {
            return new Info(false, "马走日");
        }

        Info info = isUnblocked(board, x, y, xi, yi);
        if (info.b) {
            board[xi][yi] = this;
            board[x][y] = null;
            y = yi;
            x = xi;
        }
        return info;
    }

    @Override
    public Info back(Chess[][] board, boolean isRed, char order) {
        int step = Board.getIntByCh(order);
        //未来的地址
        int yi;
        int xi;
        int up = -1;
        if (isRed) {
            xi = 9 - step;
        } else {
            xi = step - 1;
            up = 1;
        }

        if (x - xi == 1) {
            yi = y + 2 * up;
        } else if (x - xi == -1) {
            yi = y + 2 * up;
        } else if (x - xi == 2) {
            yi = y + up;
        } else if (x - xi == -2) {
            yi = y + up;
        } else {
            return new Info(false, "马走日");
        }

        Info info = isUnblocked(board, x, y, xi, yi);
        if (info.b) {
            board[xi][yi] = this;
            board[x][y] = null;
            y = yi;
            x = xi;
        }
        return info;
    }

    @Override
    public Info lateral(Chess[][] board, boolean isRed, char order) {
        return new Info(false, "马没有平移");
    }

    @Override
    public Info isUnblocked(Chess[][] board, int starX, int starY, int endX, int endY) {
        if (starX == endX && starY == endY) {
            return new Info(false, "您搁着原地踏步？");
        }

        if (starX - endX == 2) {
            //横着左跳
            if (board[starX - 1][starY] != null) {
                return new Info(false, "有阻挡");
            }
        } else if (starX - endX == -2) {
            //横着右跳
            if (board[starX + 1][starY] != null) {
                return new Info(false, "有阻挡");
            }
        } else if (starY - endY == -2) {
            //竖着上跳
            if (board[starX][starY + 1] != null) {
                return new Info(false, "有阻挡");
            }
        } else if (starY - endY == 2) {
            //竖着下跳
            if (board[starX][starY - 1] != null) {
                return new Info(false, "有阻挡");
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
            return "马";
        } else {
            return "馬";
        }
    }
}

class Soldier extends Chess {

    public Soldier(boolean isRed, int x, int y) {
        this.isRed = isRed;
        this.x = x;
        this.y = y;
        this.name = '兵';
    }

    @Override
    public Info forward(Chess[][] board, boolean isRed, char order) {
        //未来的地址
        int yi;
        if (order != '一') {
            return new Info(false, "只能走一步");
        }

        if (isRed) {
            yi = y + 1;
        } else {
            yi = y - 1;
        }

        if (yi > 9 || yi < 0) {
            return new Info(false, "越界了");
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
        return new Info(false, "不能后退");
    }

    @Override
    public Info lateral(Chess[][] board, boolean isRed, char order) {
        if (isRed && y < 5 || !isRed && y > 4) {
            return new Info(false, "没过河不能平移");
        }
        int step = Board.getIntByCh(order);
        //未来的地址
        int xi;
        if (isRed) {
            xi = 9 - step;
        } else {
            xi = step - 1;
        }

        if (x - xi != 1 && x - xi != -1) {
            return new Info(false, "只能走一步");
        }

        if (!(xi >= 0 && xi <= 9)) {
            return new Info(false, "越界了");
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

        if (board[endX][endY] != null && board[endX][endY].isRed == this.isRed) {
            return new Info(false, "你不能吃自己的子");
        }

        return new Info(true, "可行");
    }

    @Override
    public String toString() {
        if (isRed) {
            return "兵";
        } else {
            return "卒";
        }
    }
}

class Board {
    private final Chess[][] board = new Chess[9][10];

    private final Long p1;

    private final Long p2;

    //结构化棋谱，用于悔棋
    public final Stack<Move> chessStack = new Stack<>();

    //文字棋谱，记录
    public final Stack<String> chessManual = new Stack<>();

    //本次该红走棋
    public boolean next = true;

    public Board(Long p1, Long p2) {
        //初始化棋盘
        this.p1 = p1;
        this.p2 = p2;
        board[0][0] = new Car(true, 0, 0);
        board[0][2] = new Car(true, 0, 2);
        board[4][2] = new Car(true, 4, 2);
        board[4][0] = new Car(true, 4, 0);
        board[0][4] = new Car(true, 0, 4);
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
        Move move = new Move();
        move.player = user;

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
        Pattern pattern = Pattern.compile("[车車馬马相象仕士将帅砲炮兵卒前中后一二三四五六七八九][车車馬马相象仕士将帅砲炮兵卒前中后一二三四五六七八九][进退平][一二三四五六七八九]");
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

        Chess chess = move.move = info.chess;

        Info chessInfo;
        switch (order.charAt(2)) {
            case '进':
                chessInfo = chess.forward(board, isRed, order.charAt(3), move);
                break;
            case '退':
                chessInfo = chess.back(board, isRed, order.charAt(3), move);
                break;
            case '平':
                chessInfo = chess.lateral(board, isRed, order.charAt(3), move);
                break;
            default:
                chessInfo = new Info(false, "命令无效");
                break;
        }

        if (chessInfo.b) {
            next = !isRed;
            chessManual.add(order);
            chessStack.add(move);
        }

        return chessInfo;
    }

    //悔棋方法
    public Info backOff(Chess[][] board, Long user) {
        Move pop = chessStack.pop();
        if (!pop.player.equals(user)) {
            return new Info(false, "没轮到你");
        }
        board[pop.startX][pop.startY] = pop.move;
        pop.eat.x = pop.startX;
        pop.eat.y = pop.startY;

        board[pop.endX][pop.endY] = pop.eat;
        chessManual.pop();
        return new Info(true, "悔棋成功");
    }

    /**
     * 四字棋谱法：
     * 正常情况，采用【炮五进一】这种方式来记录棋谱
     * 前二字用于标记棋子，后二位标识行进方式
     * 因四子棋谱是历史计法，因此从右往左数。
     *
     * 1.标记：
     *  1.1正常情况
     *      第一个字是棋子名，第二个字指带横轴位置。
     *      例如【炮八平五】：【炮】是棋子名，【五】是指第五路，此处指位于第五路的炮。
     *  1.2重复棋子
     *      有时两个棋子会走在同一路，此时第一个字用【前后】表示，第二个字是棋子名。
     *      例如【前车进五】：【前车】是指两个车在同一路的时候，前面的那一个车。
     *  1.3三卒
     *      卒存在五个，因此可能三卒同路，此时采用【前中后】表示。
     *      例如【中卒平一】：【中卒】是指三卒同路时，中间那个卒。
     *  1.4多路双卒
     *      有时可能有位于不同路的卒有重叠的情况，如图：
     *
     *      卒口卒卒
     *      卒口口卒
     *      四三二一
     *
     *      左上角的卒就是【四前】，右下角的卒就是【一后】
     *   1.5二三卒
     *      卒口口卒
     *      卒口口卒
     *      口口口卒
     *      四三二一
     *
     *      左上角的卒就是【四前】，右中的卒就是【一中】
     *
     *  1.5 四卒
     *      当出现四、五个卒同路的时候，第一个卒为前卒，最后一个卒为后卒，中间的按照顺序。
     *      如【前卒】【二卒】【三卒】【四卒】【后卒】
     */
    public Info getChess(Chess[][] board, boolean isRed, char order1, char order2) {
        List<Character> characters = new ArrayList<Character>(){
            private static final long serialVersionUID = 5837432892626182324L;

            {
            add('一');
            add('二');
            add('三');
            add('四');
            add('五');
            add('六');
            add('七');
            add('八');
            add('九');
        }};
        if (order1 == '前' || order1 == '后' || order1 == '中' || ((order1 == '二' || order1 == '三' || order1 == '四') && order2 == '卒')) {
            //当命令为【前X】、【中X】、【后X】或【二卒】、【三卒】、【四卒】
            List<List<Chess>> boardList = new ArrayList<>();
            for (int i = 0; i < board.length; i++) {
                //遍历所有列，查看列里面的同路棋子有多少
                List<Chess> chessList = new ArrayList<>();
                for (int j = 0; j < board[0].length; j++) {
                    if (board[j][i] != null && board[j][i].name == order2 && isRed == board[j][i].isRed) {
                        chessList.add(board[j][i]);
                    }
                }
                //同一路有两个及以上棋子才行
                if (chessList.size() > 1) {
                    boardList.add(chessList);
                }
            }

            if (boardList.size() == 0) {
                return new Info(false, "没有同路的" + order2);
            }

            if (boardList.size() >= 2) {
                return new Info(false, "有多路同路的" + order2 + "请指定路数，如【四前平一】");
            }

            List<Chess> chessList = boardList.get(0);

            if (order1 == '前' && isRed || order1 == '后' && !isRed) {
                //因为数组是从底往上数的，因此红子的前和黑子的后，即为数组中的最后一个
                return new Info(true, chessList.get(chessList.size() - 1), "成功");
            } else if ((order1 == '二' || order1 == '中') && isRed) {
                //红子的二和中，即为数组中的倒数第二个
                if (chessList.size() > 2) {
                    return new Info(true, chessList.get(chessList.size() - 2), "成功");
                } else {
                    return new Info(false, "没有同路的第二颗子" + order2);
                }
            } else if (order1 == '二' || order1 == '中') {
                //黑子的二和中，即为数组中的第二个
                if (chessList.size() > 2) {
                    return new Info(true, chessList.get(1), "成功");
                } else {
                    return new Info(false, "没有同路的第二颗子" + order2);
                }
            } else if (order1 == '三' && isRed) {
                //红子的三，即为数组中的倒数第三个
                if (chessList.size() > 3) {
                    return new Info(true, chessList.get(chessList.size() - 3), "成功");
                } else {
                    return new Info(false, "没有同路的第三颗子" + order2);
                }
            } else if (order1 == '三') {
                //黑子的三，即为数组中的第三个
                if (chessList.size() > 3) {
                    return new Info(true, chessList.get(2), "成功");
                } else {
                    return new Info(false, "没有同路的第三颗子" + order2);
                }
            } else if (order1 == '四' && isRed) {
                //红子的四，即为数组中的倒数第四个
                if (chessList.size() > 4) {
                    return new Info(true, chessList.get(chessList.size() - 4), "成功");
                } else {
                    return new Info(false, "没有同路的第四颗子" + order2);
                }
            } else if (order1 == '四') {
                //黑子的四，即为数组中的第四个
                if (chessList.size() > 4) {
                    return new Info(true, chessList.get(3), "成功");
                } else {
                    return new Info(false, "没有同路的第四颗子" + order2);
                }
            }else {
                //红子的后和黑子的前，即为数组中的第一个
                return new Info(true, chessList.get(0), "成功");
            }
        } else if ((order2 == '前' || order2 == '后' || order2 == '中') && characters.contains(order1)) {
            //判断【X前】、【X中】、【X后】这种
            List<Chess> chessList = new ArrayList<>();
            for (int i = 0; i < board.length; i++) {
                int xi;
                if (isRed) {
                    xi = 9 - Board.getIntByCh(order1);
                } else {
                    xi = Board.getIntByCh(order1) - 1;
                }
                Chess chess = board[xi][i];
                if (chess != null && chess.isRed == isRed && (chess.name == '兵' || chess.name == '卒')) {
                    chessList.add(chess);
                }
            }
            if (order2 == '后' && isRed || order2 == '前' && isRed) {
                if (chessList.size() > 1) {
                    return new Info(true, chessList.get(0), "成功");
                } else {
                    return new Info(false, "指定列无同路棋子");
                }
            } else if (order2 == '中') {
                if (chessList.size() > 2) {
                    return new Info(true, chessList.get(1), "成功");
                } else {
                    return new Info(false, "指定列无同路棋子");
                }
            } else {
                if (chessList.size() > 1) {
                    return new Info(true, chessList.get(chessList.size() - 1), "成功");
                } else {
                    return new Info(false, "指定列无同路棋子");
                }
            }
        } else {
            List<Chess> chessList = new ArrayList<>();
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
    public abstract Info forward(Chess[][] board, boolean isRed, char order, Move move);

    //后退方法
    public abstract Info back(Chess[][] board, boolean isRed, char order, Move move);

    //平移方法
    public abstract Info lateral(Chess[][] board, boolean isRed, char order, Move move);

    //判断路程是否通畅
    public abstract Info isUnblocked(Chess[][] board, int starX, int starY, int endX, int endY);

    //包装一下，每次都调用这个方法，判断如果不阻挡可以行走，那就直接写入棋谱
    public Info isUnblockedWithMove(Chess[][] board, int starX, int starY, int endX, int endY, Move move) {
        Info info = isUnblocked(board, starX, starY, endX, endY);
        if (info.b) {
            move.startX = starX;
            move.startY = starY;

            move.endX = endX;
            move.endY = endY;

            move.eat = board[endX][endY];
        }
        return info;
    }

    @Override
    public String toString() {
        return "" + name;
    }
}

abstract class Chess {
    ///抽象棋子类，所有棋子都继承他
    char name;
    boolean isRed;

    int x;
    int y;

    //前进方法
    public abstract Info forward(Chess[][] board, boolean isRed, char order, Move move);

    //后退方法
    public abstract Info back(Chess[][] board, boolean isRed, char order, Move move);

    //平移方法
    public abstract Info lateral(Chess[][] board, boolean isRed, char order, Move move);

    //判断路程是否通畅
    public abstract Info isUnblocked(Chess[][] board, int starX, int starY, int endX, int endY);

    //包装一下，每次都调用这个方法，判断如果不阻挡可以行走，那就直接写入棋谱
    public Info isUnblockedWithMove(Chess[][] board, int starX, int starY, int endX, int endY, Move move) {
        Info info = isUnblocked(board, starX, starY, endX, endY);
        if (info.b) {
            move.startX = starX;
            move.startY = starY;

            move.endX = endX;
            move.endY = endY;

            move.eat = board[endX][endY];
        }
        return info;
    }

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
        this.name = '卒';
    }

    @Override
    public Info forward(Chess[][] board, boolean isRed, char order, Move move) {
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

        Info info = isUnblockedWithMove(board, x, y, x, yi, move);
        if (info.b) {
            board[x][yi] = this;
            board[x][y] = null;
            y = yi;
        }
        return info;
    }

    @Override
    public Info back(Chess[][] board, boolean isRed, char order, Move move) {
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

        Info info = isUnblockedWithMove(board, x, y, x, yi, move);
        if (info.b) {
            board[x][yi] = this;
            board[x][y] = null;
            y = yi;
        }

        return info;
    }

    @Override
    public Info lateral(Chess[][] board, boolean isRed, char order, Move move) {
        int step = Board.getIntByCh(order);
        int xi;
        if (isRed) {
            xi = 9 - step;
        } else {
            xi = step - 1;
        }

        Info info = isUnblockedWithMove(board, x, y, xi, y, move);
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
```